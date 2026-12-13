# Psono High Availability — Implementation Guide

Ubuntu 24.04 · Three nodes · Docker Swarm · PostgreSQL 16 · Redis Sentinel

> Expanded reconstruction of the original numbered guide. Commands are templates, not a tested production runbook. Mermaid diagrams replace the original interactive illustrations.

## 2. Final architecture and implementation decisions

| Node | IP | Application VIP priority | Database VIP priority |
|---|---|---:|---:|
| vm01 | 192.168.10.11 | 150 | 100 |
| vm02 | 192.168.10.12 | 100 | 150 |
| vm03 | 192.168.10.13 | 90 | 90 |

Application VIP: 192.168.10.200:443. Database VIP: 192.168.10.100:5000. Example FQDN: psono.example.com. External backup server: 192.168.10.50. Each VM: initially 8 vCPU, 16 GB RAM, 50 GB OS disk, 50 GB /data and 50 GB /db. Use independent hypervisor failure domains. All commands are on all nodes unless stated otherwise.


**Figure 1 — Final logical architecture**

```mermaid
flowchart TD
 U[Users] --> A[Application VIP :443]
 A --> H[HAProxy]
 H --> P1[Psono VM01 :10200]
 H --> P2[Psono VM02 :10200]
 H --> P3[Psono VM03 :10200]
 P1 & P2 & P3 --> D[Database VIP :5000]
 P1 & P2 & P3 --> S[Sentinel discovery :26379]
 P1 & P2 & P3 --> R[Redis primary :6379]
 S -. election .-> R
 R --> RR[Two Redis replicas]
 D --> PG[PostgreSQL primary]
 PG --> PR[Two PostgreSQL replicas]
 E[Patroni and etcd quorum] -. manages .-> PG
 PG --> B[External pgBackRest repository]
```

On the old server, inventory versions, mounts, image digest, extensions, database size and Fileserver usage. Preserve original cryptographic keys and edition.

```bash
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
# Phase A — Infrastructure preparation

## 3. Provision virtual machines

| Resource | VM01 | VM02 | VM03 |
|---|---|---|---|
| vCPU | 8 | 8 | 8 |
| RAM | 16 GB | 16 GB | 16 GB |
| OS disk | 50 GB | 50 GB | 50 GB |
| Docker disk | 50 GB | 50 GB | 50 GB |
| Database disk | 50 GB | 50 GB | 50 GB |

### Step 3.2 — IP allocation

Use the node addresses and VIPs in section 2. Keep existing DNS unchanged until cutover.

## 4. Collect information from the existing Psono server

**Scope: OLD SERVER**

**Figure 2 — Separate failure domains**

```mermaid
flowchart LR
 H1[Hypervisor 01] --> V1[VM01: OS, data, db]
 H2[Hypervisor 02] --> V2[VM02: OS, data, db]
 H3[Hypervisor 03] --> V3[VM03: OS, data, db]
```


**Figure 3 — Source inventory**

```mermaid
flowchart TD
 O[Old Psono server] --> I[Image version and digest]
 O --> D[Database and extensions]
 O --> K[Original settings and keys]
 O --> F[File repositories]
```

docker images
docker volume ls
docker inspect psono-combo --format '{{json .Mounts}}'
docker image inspect "$(docker inspect psono-combo --format '{{.Image}}')" --format '{{json .RepoDigests}}'
docker exec psono-database postgres --version
docker exec psono-database psql -U psono -d psono -c "SELECT pg_size_pretty(pg_database_size('psono'));"
```

# Phase B — Ubuntu and storage configuration

## 5. Prepare Ubuntu

```bash
apt update && apt -y full-upgrade
apt install -y chrony curl wget ca-certificates gnupg jq ufw xfsprogs rsync openssl vim netcat-openbsd dnsutils tcpdump
hostnamectl set-hostname vm01 # change per node
systemctl enable --now chrony
chronyc tracking
ip -br address
```

Add to `/etc/hosts`:
```
192.168.10.11 vm01
192.168.10.12 vm02
192.168.10.13 vm03
```

`/etc/sysctl.d/90-psono-ha.conf`:
```
net.ipv4.ip_nonlocal_bind = 1
vm.overcommit_memory = 1
vm.swappiness = 10
```
Run `sysctl --system`.


**Figure 4 — Storage separation**

## 6. Configure dedicated storage
```mermaid
flowchart LR
 A[/dev/sda 50 GB] --> O[OS /]
 B[/dev/sdb 50 GB] --> D[/data]
 C[/dev/sdc 50 GB] --> P[/db]
 D --> X[Docker, containerd, Redis, Psono]
 P --> Y[PostgreSQL, Patroni, etcd]
```

**Destructive commands: verify disks are empty and correct before formatting.**
```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL
wipefs -n /dev/sdb
wipefs -n /dev/sdc
mkfs.xfs -L data /dev/sdb
mkfs.xfs -L db /dev/sdc
mkdir -p /data /db
blkid /dev/sdb /dev/sdc
```
`/etc/fstab` (actual UUIDs):
```
UUID=REPLACE_DATA_UUID /data xfs defaults,noatime,nofail 0 0
UUID=REPLACE_DB_UUID /db xfs defaults,noatime,nofail 0 0
```
```bash
systemctl daemon-reload
mount -a
mountpoint /data && mountpoint /db
df -hT /data /db
xfs_info /data # ftype=1
mkdir -p /data/{docker,containerd,psono/{stack,config},redis/{data,conf,sentinel},haproxy/certs,backup/staging}
mkdir -p /db/{postgresql/16/data,patroni/pki,etcd,pgbackrest}
chmod 700 /data/psono/config /data/backup
mount_dependency() {
  mkdir -p /etc/systemd/system/$1.service.d
  printf '[Unit]\nRequiresMountsFor=%s\nAssertPathIsMountPoint=%s\n' "$2" "$2" > /etc/systemd/system/$1.service.d/10-mounts.conf
}
for s in docker containerd haproxy; do mount_dependency "$s" /data; done
for s in patroni etcd; do mount_dependency "$s" /db; done
systemctl daemon-reload
```
Reboot and verify mounts. Mount guards prevent services writing to the OS disk if dedicated storage is missing.


**Figure 4a — Mount protection**

```mermaid
flowchart TD
 M{Dedicated disk mounted?} -->|Yes| S[Start service]
 M -->|No| B[Block service and protect OS disk]
```

# Phase C — Docker Engine and Swarm

## 7. Install Docker Engine

```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" > /etc/apt/sources.list.d/docker.list
apt update
mkdir -p /etc/docker
```
`/etc/docker/daemon.json`:
```json
{"data-root":"/data/docker","features":{"containerd-snapshotter":false},"log-driver":"json-file","log-opts":{"max-size":"20m","max-file":"5"}}
```
```bash
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl stop docker.socket docker.service containerd
mkdir -p /etc/containerd
test -f /etc/containerd/config.toml || containerd config default > /etc/containerd/config.toml
```
Edit existing top-level containerd settings, retaining generated version and other options:
```toml
root = "/data/containerd"
state = "/run/containerd"
```
```bash
systemctl enable --now containerd docker
docker info --format '{{.DockerRootDir}}'
```

**Figure 5 — Docker storage relocation**

```mermaid
flowchart LR
 A[Default Docker and containerd storage] --> B[/data/docker and /data/containerd/]
```

## 8. Configure Docker Swarm
VM01 only:
```bash
docker swarm init --advertise-addr 192.168.10.11 --data-path-addr 192.168.10.11 --default-addr-pool 10.220.0.0/16 --default-addr-pool-mask-length 24
docker swarm join-token manager
```
VM02 and VM03, substitute local IP:
```bash
docker swarm join --token REPLACE_MANAGER_TOKEN --advertise-addr LOCAL_IP --data-path-addr LOCAL_IP 192.168.10.11:2377
```
Once:
```bash
docker node ls
for n in vm01 vm02 vm03; do docker node update --label-add psono=true "$n"; done
docker network create --driver overlay --opt encrypted --subnet 10.221.10.0/24 psono-overlay
```

**Figure 6 — Three-manager Swarm**

```mermaid
flowchart LR
 M1[Manager VM01] <--> M2[Manager VM02]
 M2 <--> M3[Manager VM03]
 M3 <--> M1
```
Quorum is two managers. Only Psono is managed by Swarm. Verify subnet availability.

# Phase D — PostgreSQL high availability

## 9. Install and configure etcd


**Figure 7 — Distributed configuration store**

```mermaid
flowchart LR
 P1[Patroni VM01] --> E1[etcd VM01]
 P2[Patroni VM02] --> E2[etcd VM02]
 P3[Patroni VM03] --> E3[etcd VM03]
 E1 <--> E2
 E2 <--> E3
 E3 <--> E1
```

Install etcd and issue per-node TLS certificates using corporate PKI or offline CA. Peer certificates need client and server authentication usages and node IP SANs. Protect keys and use separate admin and Patroni client identities.
```bash
apt install -y etcd-server etcd-client
systemctl stop etcd
chown etcd:etcd /db/etcd
chmod 700 /db/etcd
install -d -m 750 -o etcd -g etcd /etc/etcd/pki
```
`/etc/default/etcd` example VM01; change local name/IP on other nodes:
```bash
ETCD_NAME="vm01"
ETCD_DATA_DIR="/db/etcd"
ETCD_LISTEN_PEER_URLS="https://192.168.10.11:2380"
ETCD_INITIAL_ADVERTISE_PEER_URLS="https://192.168.10.11:2380"
ETCD_LISTEN_CLIENT_URLS="https://192.168.10.11:2379"
ETCD_ADVERTISE_CLIENT_URLS="https://192.168.10.11:2379"
ETCD_INITIAL_CLUSTER="vm01=https://192.168.10.11:2380,vm02=https://192.168.10.12:2380,vm03=https://192.168.10.13:2380"
ETCD_INITIAL_CLUSTER_TOKEN="psono-etcd-v1"
ETCD_INITIAL_CLUSTER_STATE="new"
ETCD_CERT_FILE="/etc/etcd/pki/node.crt"
ETCD_KEY_FILE="/etc/etcd/pki/node.key"
ETCD_TRUSTED_CA_FILE="/etc/etcd/pki/ca.crt"
ETCD_CLIENT_CERT_AUTH="true"
ETCD_PEER_CERT_FILE="/etc/etcd/pki/node.crt"
ETCD_PEER_KEY_FILE="/etc/etcd/pki/node.key"
ETCD_PEER_TRUSTED_CA_FILE="/etc/etcd/pki/ca.crt"
ETCD_PEER_CLIENT_CERT_AUTH="true"
ETCD_AUTO_COMPACTION_MODE="periodic"
ETCD_AUTO_COMPACTION_RETENTION="1h"
ETCD_QUOTA_BACKEND_BYTES="2147483648"
```
Verify `systemctl cat etcd` reads this file. Start all three in close succession.
```bash
systemctl enable --now etcd
etcdctl --endpoints=https://192.168.10.11:2379,https://192.168.10.12:2379,https://192.168.10.13:2379 --cacert=/etc/etcd/pki/ca.crt --cert=/PATH/admin.crt --key=/PATH/admin.key endpoint status --write-out=table
```
Repeat with `endpoint health` and `member list`. Require three healthy members.

## 10. Install PostgreSQL 16 and Patroni
```bash
apt install -y postgresql-common
```
Set `create_main_cluster = false` in `/etc/postgresql-common/createcluster.conf` before installing:
```bash
apt install -y postgresql-16 postgresql-client-16 postgresql-contrib patroni python3-etcd python3-psycopg2
systemctl disable --now postgresql
systemctl stop patroni
pg_lsclusters
chown -R postgres:postgres /db/postgresql /db/patroni
chmod 700 /db/postgresql/16/data /db/patroni
```
Install etcd client and PostgreSQL certificates in `/db/patroni/pki`. PostgreSQL certificates must include the node identity and database VIP IP/DNS identity for verify-full.

`/db/patroni/patroni.yml` (VM01; change local name and addresses per node):
## 11. Configure Patroni
```yaml
scope: psono-pg
namespace: /service/
name: vm01
restapi:
  listen: 192.168.10.11:8008
  connect_address: 192.168.10.11:8008
  authentication:
    username: patroni
    password: REPLACE_PATRONI_PASSWORD
etcd3:
  hosts: [192.168.10.11:2379, 192.168.10.12:2379, 192.168.10.13:2379]
  protocol: https
  cacert: /db/patroni/pki/etcd-ca.crt
  cert: /db/patroni/pki/etcd-client.crt
  key: /db/patroni/pki/etcd-client.key
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: true
    synchronous_node_count: 1
    failsafe_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: 'on'
        wal_log_hints: 'on'
        full_page_writes: 'on'
        synchronous_commit: 'on'
        max_connections: 200
        max_wal_senders: 10
        max_replication_slots: 10
        shared_buffers: 2GB
        effective_cache_size: 6GB
        maintenance_work_mem: 256MB
        work_mem: 4MB
        min_wal_size: 256MB
        max_wal_size: 2GB
        wal_keep_size: 512MB
        max_slot_wal_keep_size: 4GB
        password_encryption: scram-sha-256
        ssl: 'on'
        ssl_cert_file: /db/patroni/pki/postgres.crt
        ssl_key_file: /db/patroni/pki/postgres.key
        ssl_ca_file: /db/patroni/pki/postgres-ca.crt
      pg_hba:
        - local all postgres peer
        - hostssl replication replicator 192.168.10.11/32 scram-sha-256
        - hostssl replication replicator 192.168.10.12/32 scram-sha-256
        - hostssl replication replicator 192.168.10.13/32 scram-sha-256
        - hostssl all postgres 192.168.10.11/32 scram-sha-256
        - hostssl all postgres 192.168.10.12/32 scram-sha-256
        - hostssl all postgres 192.168.10.13/32 scram-sha-256
        - hostssl psono psono 192.168.10.11/32 scram-sha-256
        - hostssl psono psono 192.168.10.12/32 scram-sha-256
        - hostssl psono psono 192.168.10.13/32 scram-sha-256
  initdb:
    - encoding: UTF8
    - data-checksums
postgresql:
  listen: 192.168.10.11:5432
  connect_address: 192.168.10.11:5432
  data_dir: /db/postgresql/16/data
  config_dir: /db/postgresql/16/data
  bin_dir: /usr/lib/postgresql/16/bin
  pgpass: /db/patroni/.pgpass
  authentication:
    superuser:
      username: postgres
      password: REPLACE_POSTGRES_PASSWORD
      sslmode: verify-ca
      sslrootcert: /db/patroni/pki/postgres-ca.crt
    replication:
      username: replicator
      password: REPLACE_REPLICATION_PASSWORD
      sslmode: verify-ca
      sslrootcert: /db/patroni/pki/postgres-ca.crt
  remove_data_directory_on_rewind_failure: false
  remove_data_directory_on_diverged_timelines: false
tags:
  nofailover: false
  noloadbalance: false
  nosync: false
```
Verify actual HAProxy source addresses and local Patroni authentication. Strict sync mode can block writes when no eligible synchronous replica exists. Failsafe mode changes DCS outage behavior; test network partitions. REST TLS remains a production security task.

```bash
chown -R postgres:postgres /db/patroni
chmod 600 /db/patroni/patroni.yml /db/patroni/pki/*.key
systemctl edit patroni
```
Override:
```ini
[Unit]
RequiresMountsFor=/db
AssertPathIsMountPoint=/db
After=network-online.target etcd.service
Wants=network-online.target
[Service]
User=postgres
Group=postgres
ExecStart=
ExecStart=/usr/bin/patroni /db/patroni/patroni.yml
```
Validate using installed Patroni version. Start VM01 first, then VM02 and VM03.
```bash
systemctl daemon-reload
systemctl enable --now patroni
patronictl -c /db/patroni/patroni.yml list
patronictl -c /db/patroni/patroni.yml show-config
```
On primary only, `sudo -u postgres psql`:
```sql
CREATE ROLE psono LOGIN;
\password psono
CREATE DATABASE psono OWNER psono;
\c psono
CREATE EXTENSION IF NOT EXISTS ltree;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
SELECT application_name,client_addr,state,sync_state,replay_lag FROM pg_stat_replication;
SHOW data_checksums;
```
Verify source extensions before restore. Subsequent dynamic settings use `patronictl edit-config`, not bootstrap edits.

**Figure 8 — PostgreSQL replication**

```mermaid
flowchart TD
 E[etcd quorum 2 of 3] -. leader lock .-> P[Patroni primary]
 P -->|Synchronous WAL| S[Sync standby]
 P -->|Asynchronous WAL| R[Other replica]
```

# Phase E — Load balancing and virtual IPs

## 12. Install HAProxy

```bash
apt install -y haproxy keepalived
# Install existing FQDN certificate chain and key as /data/haproxy/certs/psono.pem
chmod 600 /data/haproxy/certs/psono.pem
```
`/etc/haproxy/haproxy.cfg`:
```haproxy
global
    log /dev/log local0
    user haproxy
    group haproxy
    daemon
    maxconn 4096
    stats socket /run/haproxy/admin.sock mode 660 level admin
defaults
    log global
    timeout connect 5s
    timeout client 60s
    timeout server 60s
    timeout check 5s
frontend application_http
    bind 192.168.10.200:80
    mode http
    http-request redirect scheme https code 301
frontend application_https
    bind 192.168.10.200:443 ssl crt /data/haproxy/certs/psono.pem ssl-min-ver TLSv1.2
    mode http
    option httplog
    http-request set-header X-Forwarded-For %[src]
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port 443
    default_backend psono_backend
backend psono_backend
    mode http
    balance roundrobin
    option httpchk
    http-check send meth GET uri /server/info/ ver HTTP/1.1 hdr Host psono.example.com
    http-check expect status 200
    default-server inter 3s fall 3 rise 2
    server vm01 192.168.10.11:10200 check
    server vm02 192.168.10.12:10200 check
    server vm03 192.168.10.13:10200 check
frontend postgresql_vip
    bind 192.168.10.100:5000
    mode tcp
    timeout client 30m
    default_backend postgresql_primary
backend postgresql_primary
    mode tcp
    timeout server 30m
    option httpchk
    http-check send meth GET uri /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server vm01 192.168.10.11:5432 check port 8008
    server vm02 192.168.10.12:5432 check port 8008
    server vm03 192.168.10.13:5432 check port 8008
listen local_health
    bind 127.0.0.1:8404
    mode http
    monitor-uri /healthz
```
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
systemctl enable haproxy
systemctl restart haproxy
curl -fsS http://127.0.0.1:8404/healthz
cat > /usr/local/sbin/check-haproxy.sh <<'SCRIPT'
#!/bin/sh
systemctl is-active --quiet haproxy || exit 1
curl -fsS --max-time 2 http://127.0.0.1:8404/healthz >/dev/null
SCRIPT
chmod 755 /usr/local/sbin/check-haproxy.sh
```
## 13. Install and configure Keepalived

| Node | Application priority | Database priority |
|---|---:|---:|
| VM01 | 150 | 100 |
| VM02 | 100 | 150 |
| VM03 | 90 | 90 |
`/etc/keepalived/keepalived.conf` VM01 example; change interface, router ID, source, peers and priorities per node.
```conf
global_defs {
    router_id VM01
    enable_script_security
    script_user root
}
vrrp_script check_haproxy {
    script "/usr/local/sbin/check-haproxy.sh"
    interval 2
    timeout 3
    fall 2
    rise 2
    weight 0
}
vrrp_instance VI_APPLICATION {
    state BACKUP
    interface ens192
    virtual_router_id 51
    priority 150
    advert_int 1
    nopreempt
    unicast_src_ip 192.168.10.11
    unicast_peer {
        192.168.10.12
        192.168.10.13
    }
    virtual_ipaddress {
        192.168.10.200/24 dev ens192
    }
    track_script {
        check_haproxy
    }
}
vrrp_instance VI_DATABASE {
    state BACKUP
    interface ens192
    virtual_router_id 52
    priority 100
    advert_int 1
    nopreempt
    unicast_src_ip 192.168.10.11
    unicast_peer {
        192.168.10.12
        192.168.10.13
    }
    virtual_ipaddress {
        192.168.10.100/24 dev ens192
    }
    track_script {
        check_haproxy
    }
}
```
```bash
keepalived -t -f /etc/keepalived/keepalived.conf
systemctl enable --now keepalived
ip -br address
psql 'host=192.168.10.100 port=5000 dbname=psono user=psono sslmode=verify-full sslrootcert=/PATH/postgres-ca.crt'
```

**Figure 9 — Application and database routing**

```mermaid
flowchart LR
 A[App VIP] --> H[HAProxy round robin] --> P[Healthy Psono tasks]
 D[DB VIP] --> T[HAProxy primary check] --> PG[Current PostgreSQL primary]
```
With nopreempt, recovered nodes do not automatically reclaim VIPs. Verify initial ownership; both VIPs can reside on one surviving node.


**Figure 10 — VIP failover**

```mermaid
flowchart TD
 A[Normal: App VIP VM01, DB VIP VM02] --> B{Failure}
 B -->|VM01| C[Both VIPs may move to VM02]
 B -->|VM02| D[Both VIPs may move to VM01]
 B -->|VM03| E[Preferred owners unchanged]
```

# Phase F — Redis and Redis Sentinel

## 14. Configure Redis

Standalone Compose on each node. Generate separate shared Redis and Sentinel passwords with `openssl rand -hex 24`. Pin a tested Redis release/digest.

`/data/redis/conf/redis.conf` (VM01):
```conf
bind 127.0.0.1 192.168.10.11
port 6379
protected-mode yes
daemonize no
requirepass REPLACE_REDIS_PASSWORD
masterauth REPLACE_REDIS_PASSWORD
dir /data
appendonly yes
appendfsync everysec
maxmemory 512mb
maxmemory-policy noeviction
min-replicas-to-write 1
min-replicas-max-lag 10
replica-announce-ip 192.168.10.11
replica-announce-port 6379
tcp-keepalive 60
```
Change local IP on other nodes and initially add `replicaof 192.168.10.11 6379` on VM02 and VM03.

`/data/redis/sentinel/sentinel.conf` (VM01):
```conf
bind 127.0.0.1 192.168.10.11
port 26379
protected-mode yes
daemonize no
dir /sentinel
requirepass REPLACE_SENTINEL_PASSWORD
sentinel monitor psono-redis 192.168.10.11 6379 2
sentinel auth-pass psono-redis REPLACE_REDIS_PASSWORD
sentinel down-after-milliseconds psono-redis 5000
sentinel failover-timeout psono-redis 60000
sentinel parallel-syncs psono-redis 1
sentinel announce-ip 192.168.10.11
sentinel announce-port 26379
```
Change local IP per node. Verify peer authentication with identical Sentinel passwords.

`/data/redis/docker-compose.yml`:
```yaml
services:
  redis:
    image: redis:REPLACE_PINNED_VERSION
    container_name: psono-redis
    network_mode: host
    restart: unless-stopped
    command: [redis-server, /conf/redis.conf]
    volumes:
      - /data/redis/conf:/conf
      - /data/redis/data:/data
    mem_limit: 1g
  sentinel:
    image: redis:REPLACE_PINNED_VERSION
    container_name: psono-sentinel
    network_mode: host
    restart: unless-stopped
    command: [redis-sentinel, /sentinel/sentinel.conf]
    volumes:
      - /data/redis/sentinel:/sentinel
    mem_limit: 256m
```
Check `docker run --rm redis:REPLACE_PINNED_VERSION id redis`. Assign actual UID/GID and restrict file permissions while allowing config rewrites. Start Redis VM01 first, then replicas, then Sentinel everywhere.
```bash
cd /data/redis
docker compose up -d redis
docker compose up -d sentinel
docker exec -it psono-redis redis-cli --askpass INFO replication
docker exec -it psono-sentinel redis-cli -p 26379 --askpass SENTINEL get-master-addr-by-name psono-redis
docker exec -it psono-sentinel redis-cli -p 26379 --askpass SENTINEL CKQUORUM psono-redis
```

**Figure 11 — Native Sentinel discovery**

```mermaid
flowchart TD
 P[Psono] -->|Discover primary| S[Three Sentinels]
 P -->|Cache reads and writes| R[Redis primary]
 S -. election .-> R
 R --> R2[Replica]
 R --> R3[Replica]
 P -->|Persistent data independently| DB[PostgreSQL VIP]
```
Native Sentinel support must be verified for the pinned Psono image. If unsupported, use a Redis HAProxy frontend on DB VIP :6379 with authenticated primary-role health checks; do not deploy both client approaches blindly. Redis TLS and Sentinel TLS remain to be configured and tested. Redis is not a database proxy.

# Phase G — Backup infrastructure

## 15. Install pgBackRest and configure external backups


**Figure 12 — External backup infrastructure**

```mermaid
flowchart TD
 PG[PostgreSQL cluster] -->|Physical backup and WAL| B[External encrypted repository]
 VIP[Database VIP] --> L[Coordinated pg_dump job] --> B
 C[Original keys, configs, etcd snapshots] -->|Encrypted archive| B
 B --> T[Isolated restore test]
```
Install compatible pgBackRest versions on all DB hosts and independent backup server. Configure restricted SSH in both directions, verify host keys, and prepare repository account and permissions.
```bash
apt install -y pgbackrest
pgbackrest version
# Backup server only; create pgbackrest account first if absent
install -d -m 750 -o pgbackrest -g pgbackrest /backup/psono/{pgbackrest,logical,configurations}
```
DB hosts `/etc/pgbackrest/pgbackrest.conf`:
```ini
[psono]
pg1-path=/db/postgresql/16/data
[global]
repo1-host=192.168.10.50
repo1-host-user=pgbackrest
log-level-console=info
process-max=2
```
Repository host configuration:
```ini
[psono]
pg1-host=192.168.10.11
pg1-host-user=postgres
pg1-path=/db/postgresql/16/data
pg2-host=192.168.10.12
pg2-host-user=postgres
pg2-path=/db/postgresql/16/data
pg3-host=192.168.10.13
pg3-host-user=postgres
pg3-path=/db/postgresql/16/data
[global]
repo1-path=/backup/psono/pgbackrest
repo1-retention-full=4
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=REPLACE_BACKUP_ENCRYPTION_KEY
backup-standby=y
start-fast=y
process-max=3
log-level-console=info
```
Configure encryption credentials wherever required by installed version, with protected permissions. Create stanza on backup server:
```bash
sudo -u pgbackrest pgbackrest --stanza=psono stanza-create
```
Merge into existing dynamic Patroni config using `patronictl -c /db/patroni/patroni.yml edit-config`:
```yaml
postgresql:
  parameters:
    archive_mode: 'on'
    archive_command: 'pgbackrest --stanza=psono archive-push %p'
    archive_timeout: 60s
```
Restart through Patroni one node at a time; verify sync standby availability. On backup server:
```bash
sudo -u pgbackrest pgbackrest --stanza=psono check
sudo -u pgbackrest pgbackrest --stanza=psono --type=full backup
sudo -u pgbackrest pgbackrest --stanza=psono info
```
`/etc/cron.d/psono-pgbackrest` example:
```cron
0 1 * * 0 pgbackrest /usr/bin/pgbackrest --stanza=psono --type=full backup
0 1 * * 1-6 pgbackrest /usr/bin/pgbackrest --stanza=psono --type=diff backup
0 7,13,19 * * * pgbackrest /usr/bin/pgbackrest --stanza=psono --type=incr backup
```
Daily logical backup from one authorized runner, with protected .pgpass and verified TLS:
```bash
pg_dump --dbname='host=192.168.10.100 port=5000 dbname=psono user=psono sslmode=verify-full sslrootcert=/PATH/postgres-ca.crt' -Fc --no-owner --no-acl -f psono.dump
```
Encrypt logical dumps before long-term storage. Back up globals with `pg_dumpall --globals-only` using authorized credentials. Include original Psono settings, Swarm stack and secret source files, Patroni, etcd snapshots, Redis/Sentinel, HAProxy, Keepalived, PKI and attachments. Use independent encrypted storage and preferably immutable copies. Monitor job failures and WAL archive delay; test restore monthly. Do not retain permanent backups on the 50 GB production disks.

# Phase H — Psono application deployment

## 16. Prepare Psono settings

Copy original settings and client config to `/data/psono/config/` securely. Preserve all cryptographic keys. Merge only required connection changes:
```yaml
DATABASES:
  default:
    ENGINE: django.db.backends.postgresql_psycopg2
    NAME: psono
    USER: psono
    PASSWORD: REPLACE_PSONO_DB_PASSWORD
    HOST: '192.168.10.100'
    PORT: '5000'
    OPTIONS:
      sslmode: verify-full
      sslrootcert: /etc/psono/postgres-ca.crt
CACHE_ENABLE: True
CACHE_REDIS: True
CACHE_REDIS_SENTINEL: True
CACHE_REDIS_LOCATION: 'redis://:REPLACE_REDIS_PASSWORD@psono-redis/13'
CACHE_REDIS_SENTINELS:
  - ['192.168.10.11', 26379]
  - ['192.168.10.12', 26379]
  - ['192.168.10.13', 26379]
CACHE_REDIS_SENTINEL_KWARGS:
  password: REPLACE_SENTINEL_PASSWORD
  socket_connect_timeout: 5
  socket_timeout: 5
THROTTLING: True
```
Verify exact image's supported cache settings, secret names and trusted proxy behavior. Do not replace original keys with generated values.

**Figure 13 — Swarm secrets and configs**

## 17. Create Swarm secrets and configs
```mermaid
flowchart TD
 S[settings.yaml - secret] --> M[Swarm managers]
 C[config.json - config] --> M
 M --> P1[Psono VM01]
 M --> P2[Psono VM02]
 M --> P3[Psono VM03]
```
Once:
```bash
chmod 600 /data/psono/config/settings.yaml
docker secret create psono_settings_v1 /data/psono/config/settings.yaml
docker config create psono_web_config_v1 /data/psono/config/config.json
docker config create psono_postgres_ca_v1 /PATH/postgres-ca.crt
docker secret ls
docker config ls
```
## 18. Prepare Psono Docker stack
`/data/psono/stack/docker-stack.yml`:
```yaml
version: '3.8'
services:
  psono:
    image: psono/psono-combo@sha256:REPLACE_EXISTING_IMAGE_DIGEST
    networks: [psono-overlay]
    ports:
      - target: 80
        published: 10200
        protocol: tcp
        mode: host
    secrets:
      - source: psono_settings_v1
        target: /root/.psono_server/settings.yaml
        uid: '0'
        gid: '0'
        mode: 0400
    configs:
      - source: psono_web_config_v1
        target: /usr/share/nginx/html/config.json
        mode: 0444
      - source: psono_postgres_ca_v1
        target: /etc/psono/postgres-ca.crt
        mode: 0444
    healthcheck:
      test: [CMD-SHELL, "curl -fsS -H 'Host: psono.example.com' http://127.0.0.1/server/info/ >/dev/null || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 60s
    deploy:
      mode: global
      placement:
        constraints: [node.labels.psono == true]
      restart_policy:
        condition: any
        delay: 5s
        window: 60s
      update_config:
        parallelism: 1
        delay: 30s
        order: stop-first
        monitor: 90s
        failure_action: rollback
        max_failure_ratio: 0
      rollback_config:
        parallelism: 1
        delay: 15s
        order: stop-first
      resources:
        limits: {cpus: '2.0', memory: 2G}
        reservations: {cpus: '0.5', memory: 512M}
networks:
  psono-overlay: {external: true}
secrets:
  psono_settings_v1: {external: true}
configs:
  psono_web_config_v1: {external: true}
  psono_postgres_ca_v1: {external: true}
```
Verify image edition, runtime UID, read-only mount compatibility, curl availability, portal config paths, startup migrations and health endpoint. Do not deploy production stack until restore is complete.


**Figure 14 — Global service with host-mode publishing**

```mermaid
flowchart TD
 H[HAProxy] --> V1[VM01 host 10200]
 H --> V2[VM02 host 10200]
 H --> V3[VM03 host 10200]
 V1 --> P1[Psono port 80]
 V2 --> P2[Psono port 80]
 V3 --> P3[Psono port 80]
```

# Phase I — Network and security

## 19. Configure firewall rules


**Figure 15 — Network isolation**

```mermaid
flowchart TD
 U[Client network] --> F[Firewall: HTTPS]
 F --> A[Application VIP]
 A --> C[Restricted cluster network]
 C --> D[Database, Redis, etcd and management]
```

| Traffic | Port/protocol |
|---|---|
| Clients to application VIP | TCP 80/443 |
| HAProxy to Psono | TCP 10200 |
| Psono to database VIP | TCP 5000 |
| HAProxy to PostgreSQL | TCP 5432 |
| Patroni REST | TCP 8008 |
| etcd client/peer | TCP 2379/2380 |
| Redis/Sentinel | TCP 6379/26379 |
| Swarm | TCP 2377, TCP/UDP 7946, UDP 4789, ESP 50 |
| VRRP | IP protocol 112 |
| Backup | TCP 22, 5000 as required |

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow from REPLACE_ADMIN_SUBNET to any port 22 proto tcp
ufw allow to 192.168.10.200 port 443 proto tcp
ufw allow to 192.168.10.200 port 80 proto tcp
for ip in 192.168.10.11 192.168.10.12 192.168.10.13; do
  for port in 10200 5432 8008 2379 2380 6379 26379 2377 7946; do
    ufw allow from "$ip" to any port "$port" proto tcp
  done
  ufw allow from "$ip" to 192.168.10.100 port 5000 proto tcp
  ufw allow from "$ip" to any port 7946 proto udp
  ufw allow from "$ip" to any port 4789 proto udp
done
```
Before enabling, configure VRRP/ESP rules, backup and monitoring access, Docker-compatible forwarding restrictions or upstream firewall. UFW alone may not restrict published container ports. Test management access independently. Complete backend TLS, Patroni REST TLS and Redis/Sentinel TLS or obtain explicit approval for network isolation. Validate all source IPs and certificate identities.

# Phase J — Migration

## 20. Migrate the existing Psono environment


**Figure 16 — Controlled migration**

```mermaid
flowchart TD
 O[Old Psono] --> F[Freeze all writers]
 F --> D[Final database dump and original keys]
 D --> R[Restore once to new primary via VIP]
 R --> V[Validate data and schema]
 V --> S[Deploy three Psono tasks]
 S --> T[Test login and decryption]
 T --> DNS[DNS cutover]
```
Rehearse first. Check PostgreSQL version compatibility, extensions, encoding, collation, capacity, attachments and backups. Reduce DNS TTL in advance. Stop old Psono and all other writers; keep old DB running.
```bash
# Old server
umask 077
docker stop psono-combo
docker exec psono-database pg_dump -U psono -d psono -Fc --no-owner --no-acl > /SECURE_STAGING/psono-final.dump
# Check exit status before continuing
sha256sum /SECURE_STAGING/psono-final.dump > /SECURE_STAGING/psono-final.dump.sha256
```
Transfer securely. Verify checksum (use matching filename/path) and archive listing. Restore once into empty destination:
```bash
pg_restore --list /data/backup/staging/psono-final.dump
pg_restore --dbname='host=192.168.10.100 port=5000 dbname=psono user=postgres sslmode=verify-full sslrootcert=/PATH/postgres-ca.crt' --no-owner --no-acl --role=psono --exit-on-error --single-transaction /data/backup/staging/psono-final.dump
```
Resolve extension ownership and privileged extension creation in rehearsal. Compare row counts, database size and extension versions. Restore attachments to supported shared storage if used. Execute any required schema migration once using exact image documentation; prevent concurrent automatic migrations.
```bash
cd /data/psono/stack
docker stack deploy -c docker-stack.yml psono
docker stack services psono
docker service ps psono_psono
docker service logs --tail 100 psono_psono
curl --resolve psono.example.com:443:192.168.10.200 https://psono.example.com/server/info/
```
Test browser using hosts override, existing logins, decryption, 2FA, sharing, extensions, API keys and attachments. Switch DNS to application VIP only after approval. Keep old server write-fenced; after new writes, rollback requires reconciliation or reverse migration, not merely DNS reversal.

# Phase K — Monitoring and alerting

## 21. Configure centralized monitoring

```bash
apt install -y prometheus-node-exporter
systemctl enable --now prometheus-node-exporter
```

**Figure 17 — Centralized monitoring**

```mermaid
flowchart LR
 N[Host and service exporters] --> P[Independent Prometheus]
 P --> G[Grafana]
 P --> A[Alertmanager]
```
Integrate PostgreSQL, Redis, HAProxy, etcd, Patroni, application probes and backup checks. Restrict exporter ports. Initial warning/critical disk thresholds 75/85%, Redis memory 75/90%, certificate expiry 30/7 days. Alert on lost quorum, sync standby loss, blocked writes, task loss, WAL archive delay, backup failure and etcd fsync latency. Full exporter and alert configuration depends on monitoring platform.

# Phase L — High availability testing

## 22. Perform failover tests

Perform before cutover, one failure at a time; restore full health between tests.

| Test | Procedure | Expected |
|---|---|---|
| Psono task | Stop one identified task container | HAProxy removes it; Swarm replaces it |
| HAProxy | `systemctl stop haproxy` on VIP owner | VIP moves; restart HAProxy afterward |
| PostgreSQL | `patronictl -c /db/patroni/patroni.yml switchover` | Eligible replica promoted; VIP routes to it |
| Redis | `docker compose stop redis` on primary | Sentinel promotes replica; client reconnects |
| VM failure | Power off one VM in approved test | Two nodes maintain quorum; service recovers |


**Figure 18 — Cluster failover**

```mermaid
flowchart LR
 A[VM01 failed] -. unavailable .-> X[No traffic]
 B[VM02 surviving] <--> C[VM03 surviving]
 B --> Q[Quorum 2 of 3]
 C --> Q
 Q --> S[Service after convergence]
```
Measure actual recovery. Proposed targets: task 60s, VIP 10s, PostgreSQL and Redis 60s, VM failure 90s. Not guarantees. Two-node loss is outside normal HA tolerance; strict sync may block writes and failsafe behavior requires testing.

# Phase M — Disaster recovery

## 23. Test PostgreSQL point-in-time recovery


**Figure 19 — Point-in-time recovery**

```mermaid
flowchart LR
 B[Midnight physical backup] --> W[Archived WAL]
 W --> T[Recovery target before deletion]
 T --> R[Isolated recovered database]
```
Example isolated PITR (never on running production Patroni member):
```bash
sudo -u postgres pgbackrest --stanza=psono --pg1-path=/db/recovery/data --type=time --target='REPLACE_TIMESTAMP_WITH_TIMEZONE' --target-action=promote restore
```
Prepare compatible software, repository credentials, isolated network and sufficient storage. Start recovered database with isolated configuration and port. Validate with matching Psono image and original keys. For total cluster loss: provision VMs, recover PKI/config, establish fresh or controlled DCS, restore one authoritative primary, rebuild replicas, recreate Swarm and secrets, rebuild Redis/Sentinel, restore attachments, deploy Psono, validate, restore VIP/DNS. Never blindly restore stale etcd leader locks. Proposed RPO 5 minutes, RTO 60 minutes; verify through recovery drills.
## 24. Complete cluster disaster recovery sequence

# Phase N — Maintenance and lifecycle management

## 25. Rolling Psono upgrades


**Figure 20 — Rolling updates**

```mermaid
flowchart LR
 A[VM01 v1 / VM02 v1 / VM03 v1] --> B[VM01 v2 / VM02 v1 / VM03 v1]
 B --> C[VM01 v2 / VM02 v2 / VM03 v1]
 C --> D[All nodes v2]
```

Compatible application-only rolling upgrade:
```bash
docker service update --image psono/psono-combo@sha256:NEW_IMAGE_DIGEST psono_psono
docker service ps psono_psono
# Application rollback if necessary
docker service rollback psono_psono
```
Update maintained stack file. Database schema changes may require maintenance window; Swarm rollback does not reverse schema changes.

## 26. Update Swarm secrets and configs
Versioned secret rotation:
```bash
docker secret create psono_settings_v2 /data/psono/config/settings.yaml
# Update stack references before deploying
docker stack deploy -c /data/psono/stack/docker-stack.yml psono
```
## 27. Ubuntu maintenance
Keep old secrets until rollback window expires. Coordinate server-side credential changes. For OS maintenance, drain one node, move PostgreSQL/Redis primary and VIPs if necessary, patch and reboot, reactivate and verify full health:
```bash
docker node update --availability drain vm01
# On drained VM: apt update && apt upgrade; reboot
# From manager after recovery:
docker node update --availability active vm01
```
Swarm drain does not stop host services or standalone Redis.

# Phase O — Final verification

## 28. Operational verification commands

| Component | Verification |
|---|---|
| Storage | `df -hT /data /db` |
| Swarm | `docker node ls` |
| Psono | `docker service ps psono_psono` |
| Patroni | `patronictl -c /db/patroni/patroni.yml list` |
| HAProxy | `systemctl status haproxy` |
| Keepalived | `ip -br address` |
| Redis | Authenticated `INFO replication` |
| etcd | `etcdctl endpoint health` with TLS |
| Backup | `pgbackrest --stanza=psono info` |

## 29. Final storage structure

```text
/data/
├── docker/swarm/
├── containerd/
├── psono/stack/
├── psono/config/
├── redis/data/
├── redis/conf/
├── redis/sentinel/
├── haproxy/certs/
└── backup/staging/
/db/
├── postgresql/16/data/
├── patroni/patroni.yml
├── patroni/pki/
├── etcd/
└── pgbackrest/
```

## 30. Master implementation checklist
- [ ] Inventory source version, edition, DB size, extensions and Fileserver.
- [ ] Provision three independent VMs, reserve addresses, validate disk capacity.
- [ ] Mount /data and /db; verify service mount guards after reboot.
- [ ] Install Docker, configure data-root, establish three-manager Swarm.
- [ ] Issue certificates; establish etcd quorum and PostgreSQL replication.
- [ ] Validate strict synchronous policy, rewind and failover.
- [ ] Configure HAProxy and Keepalived; verify both VIPs.
- [ ] Deploy Redis and Sentinel; verify primary discovery and failover.
- [ ] Establish external encrypted backup, WAL archiving and restore test.
- [ ] Preserve original Psono keys; pin image; create secrets/configs.
- [ ] Complete firewall, TLS and trusted proxy validation.
- [ ] Rehearse migration and attachment recovery.
- [ ] Freeze source writes, dump, restore once, validate, deploy and cut over.
- [ ] Configure monitoring, alerts and maintenance procedures.
- [ ] Measure component and VM failover, PITR, RPO and RTO.
- [ ] Obtain production approval and document rollback limitations.

## 31. Final architecture summary

| Technology | Deployment | Responsibility |
|---|---|---|
| Ubuntu 24.04 | Three VMs | OS |
| Docker Engine | All nodes | Runtime |
| Swarm | Three managers | Orchestration |
| Psono | Global service | Password management |
| HAProxy / Keepalived | Host services | Load balancing and VIPs |
| Redis / Sentinel | Standalone Compose | Cache and election |
| PostgreSQL 16 / Patroni / etcd | Host services | Persistent database and HA |
| pgBackRest / pg_dump | External repository and runner | Backup and PITR |
| Monitoring | Independent infrastructure | Operational visibility |

## 32. Official technical references

- [Original GitHub guide](https://github.com/rezarafiei1986/Psono/blob/main/Psono%20High%20Availability%20Implementation%20Guide.md)
- [Psono cache configuration](https://doc.psono.com/admin/configuration/cache.html)
- [Docker Swarm](https://docs.docker.com/engine/swarm/)
- [Patroni](https://patroni.readthedocs.io/)
- [PostgreSQL 16](https://www.postgresql.org/docs/16/)
- [etcd](https://etcd.io/docs/)
- [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [pgBackRest](https://pgbackrest.org/user-guide.html)
- [HAProxy](https://docs.haproxy.org/)

## 33. Final assessment and outstanding requirements

This expanded Markdown reconstruction retains the preceding guide's XFS, strict synchronous replication, native Sentinel (conditional on image support), separate VIPs and external pgBackRest design. Actual Psono edition/version, network, PKI, database capacity, attachment storage, backup server, TLS completion and firewall backend are not confirmed. Commands have not been executed against your environment. The diagrams are illustrative, not measured failover outcomes. Review and test before production.
