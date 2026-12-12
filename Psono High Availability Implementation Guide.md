# Psono High Availability Implementation Guide

*Three-node HA: HAProxy + Keepalived, Docker Swarm, Redis Sentinel, PostgreSQL 16 + Patroni + etcd on Ubuntu 24.04 LTS*

**Scope tags used in every step**

- **\[ALL NODES\]** run the identical command on VM01, VM02 and VM03
- **\[PER NODE\]** run on all three, but with node-specific values (IP, name)
- **\[VM01 ONLY\]** run on one node only
- **\[ONCE\]** a cluster-wide action; run it from one node a single time

## 1. Architecture review

**Verdict: the architecture is suitable.** It removes every single point of failure on the application path (VIP, load balancer, application, cache, database, consensus store). Nine changes are recommended; the rest of this guide already implements them.

| # | Finding | Recommendation |
| --- | --- | --- |
| 1 | Psono's cache setting accepts a single Redis URL and is not Sentinel-aware. | Keep Sentinel for election, but put HAProxy in front of Redis (it routes only to the node reporting `role:master`) on the Database VIP, port 6379. |
| 2 | Swarm's routing mesh adds a hidden hop and weak health awareness. | Run Psono as a **global** Swarm service (one task per node), publish port 10200 in **host** mode, and let HAProxy health-check the three nodes directly. |
| 3 | `settings.yaml` bind-mounted from disk must be identical on three nodes. | Store it as a **Swarm secret** and `config.json` as a **Swarm config**: one source of truth, distributed automatically. |
| 4 | Two VIPs both landing on the same node would concentrate load and failure impact. | Two VRRP instances with opposite priorities: Application VIP prefers VM01, Database VIP prefers VM02. Both track the HAProxy process. |
| 5 | Default Patroni replication is asynchronous, so a failover can lose the last transactions. | Enable `synchronous_mode` (non-strict): near-zero data loss, and writes still continue if both replicas are down. |
| 6 | etcd co-located with PostgreSQL is acceptable for three nodes, but quorum is critical. | Keep etcd data on `/db`, firewall 2379/2380 to the three nodes only. If two etcd members are lost, Patroni demotes the primary (read-only outage). Plan for it. |
| 7 | The design has no backup target outside the VMs. | Nightly `pg_dump` plus an encrypted config backup, copied **off-cluster**. Optionally add WAL archiving (pgBackRest) later for point-in-time recovery. |
| 8 | Psono file-transfer repositories on local disk are not shared between nodes. | If file repositories are used, move them to S3-compatible or shared storage. Verify before cutover. |
| 9 | `latest` image tags make rebuilds non-reproducible. | Pin the same Psono image version your current server runs, then upgrade deliberately. |

Two further notes:

- Swarm is heavier than strictly necessary for three identical stateless containers; Docker Compose on each node would also work. It is kept here as designed because it gives rolling updates and centralised secrets. Redis and PostgreSQL are deliberately **outside** Swarm.
- Place the three VMs on **different hypervisor hosts and datastores** (anti-affinity). Otherwise one host failure defeats the whole design.

## 2. Reference design

| Item | VM01 | VM02 | VM03 |
| --- | --- | --- | --- |
| Hostname | vm01 | vm02 | vm03 |
| Node IP | 192.168.10.11 | 192.168.10.12 | 192.168.10.13 |
| Application VIP priority | 150 (primary) | 100 | 90 |
| Database VIP priority | 100 | 150 (primary) | 90 |

Node IPs are examples; substitute your own. Define them in your notes before starting.

| Endpoint | Address | Served by |
| --- | --- | --- |
| Application VIP | 192.168.10.200:443 (DNS name e.g. `psono.example.com`) | HAProxy, then Psono on port 10200 of each node |
| Database VIP | 192.168.10.100:5000 | HAProxy, then the current Patroni leader |
| Redis (via Database VIP) | 192.168.10.100:6379 | HAProxy, then the current Redis master |

| Port | Protocol | Purpose | Allowed from |
| --- | --- | --- | --- |
| 443, 80 | TCP | Application VIP | Users / clients |
| 10200 | TCP | Psono Combo (host mode) | Cluster nodes |
| 5432 / 8008 | TCP | PostgreSQL / Patroni REST | Cluster nodes |
| 2379 / 2380 | TCP | etcd client / peer | Cluster nodes |
| 6379 / 26379 | TCP | Redis / Sentinel | Cluster nodes |
| 2377, 7946 (TCP+UDP), 4789 (UDP) |  | Docker Swarm | Cluster nodes |
| VRRP | IP protocol 112 | Keepalived | Cluster nodes |

**Passwords and secrets.** Generate each one separately and store it in your password manager (not on the VMs, apart from where a step requires it): `openssl rand -hex 24`. Hex avoids characters that break YAML and URLs. You need: postgres superuser, replication user, Patroni REST, `psono` DB user, Redis, Keepalived auth.

## 3. Base operating system  **\[ALL NODES\]** unless marked

Assumes Ubuntu 24.04 LTS is installed with static IPs. Work as root (`sudo -i`).

```bash
hostnamectl set-hostname vm01          # [PER NODE] vm01 / vm02 / vm03

cat >> /etc/hosts <<'EOF'
192.168.10.11  vm01
192.168.10.12  vm02
192.168.10.13  vm03
EOF

apt update && apt -y full-upgrade
apt -y install chrony curl ca-certificates gnupg jq ufw xfsprogs rsync
systemctl enable --now chrony
chronyc tracking                        # clocks must agree; Patroni and etcd depend on it

cat > /etc/sysctl.d/90-psono-ha.conf <<'EOF'
net.ipv4.ip_nonlocal_bind = 1
vm.overcommit_memory = 1
vm.swappiness = 10
EOF
sysctl --system
ip -br a                                # note the interface name (e.g. ens192): needed for Keepalived
```

`ip_nonlocal_bind` lets HAProxy bind to a VIP that the node does not currently hold. `overcommit_memory` is required by Redis.

## 4. Storage  **\[ALL NODES\]**

> **Destructive step.** `mkfs` erases the disk. Confirm with `lsblk -f` that `/dev/sdb` and `/dev/sdc` are the empty 50 GB disks on every node first.

```bash
lsblk -f
mkfs.xfs -L data /dev/sdb
mkfs.xfs -L db   /dev/sdc
mkdir -p /data /db
cat >> /etc/fstab <<'EOF'
LABEL=data  /data  xfs  defaults,noatime,nofail  0 0
LABEL=db    /db    xfs  defaults,noatime,nofail  0 0
EOF
systemctl daemon-reload
mount -a
findmnt /data /db                       # both must be listed

mkdir -p /data/{docker,psono,haproxy/certs,backup} /data/redis/{data,conf}
mkdir -p /db/{postgresql,patroni,etcd,backup}
chmod 700 /data/psono /data/backup
```

**Service dependencies.** `nofail` keeps the VM reachable if a disk is missing, so we explicitly stop services from starting on the root filesystem in that case:

```bash
dep() { d=/etc/systemd/system/$1.service.d; mkdir -p $d; printf '[Unit]\nRequiresMountsFor=%s\n' "$2" > $d/10-mounts.conf; }
dep docker /data
dep haproxy /data
dep etcd /db
dep patroni /db
systemctl daemon-reload
```

Ownership of `/db/*` and the Redis directories is set in the sections for those components.

## 5. Docker Engine and Swarm

### 5.1 Install Docker with root `/data/docker`  **\[ALL NODES\]**

The daemon configuration is written **before** installation so the first start already uses `/data`.

```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list
apt update

mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'EOF'
{
  "data-root": "/data/docker",
  "features": { "containerd-snapshotter": false },
  "log-driver": "json-file",
  "log-opts": { "max-size": "20m", "max-file": "5" }
}
EOF

apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
docker info | grep -E 'Docker Root Dir|Storage Driver'
```

Expected: `Docker Root Dir: /data/docker` and `Storage Driver: overlay2`. Newer Docker releases default to the containerd image store, which keeps layers under `/var/lib/containerd` on the root disk; the `containerd-snapshotter: false` line prevents that. After pulling the first image, `du -sh /var/lib/containerd` must stay small. Do **not** enable `live-restore`: it is incompatible with Swarm mode.

If your servers have no Internet access, mirror the Docker apt repository internally or use Ubuntu's `docker.io` package with the same `daemon.json`.

### 5.2 Initialise the swarm  **\[VM01 ONLY\]**

```bash
docker swarm init --advertise-addr 192.168.10.11 --listen-addr 192.168.10.11:2377
docker swarm join-token manager        # copy the full join command it prints
```

If your LAN overlaps Docker's default internal ranges (10.0.0.0/8, 172.16.0.0/12), add `--default-addr-pool` to the init command with a free range.

### 5.3 Join the other managers  **\[PER NODE: VM02, VM03\]**

```bash
docker swarm join --token <MANAGER_TOKEN> --advertise-addr 192.168.10.12 192.168.10.11:2377   # use .13 on VM03
```

### 5.4 Verify  **\[VM01 ONLY\]**

```bash
docker node ls
```

Expect three nodes, all `Ready`: one `Leader` and two `Reachable`. Three managers tolerate the loss of one.

## 6. etcd (cluster state store)

Patroni keeps its leader lock in etcd. Three members tolerate the loss of one.

### 6.1 Install  **\[ALL NODES\]**

```bash
apt -y install etcd-server etcd-client
systemctl stop etcd                     # the package starts a default instance on the root disk
rm -rf /var/lib/etcd/default
chown etcd:etcd /db/etcd && chmod 700 /db/etcd
```

### 6.2 Configure  **\[PER NODE\]**

Change only the first line on each node (vm02 / 192.168.10.12, vm03 / 192.168.10.13).

```bash
NODE_NAME=vm01; NODE_IP=192.168.10.11

cat > /etc/default/etcd <<EOF
ETCD_NAME=${NODE_NAME}
ETCD_DATA_DIR=/db/etcd
ETCD_LISTEN_PEER_URLS=http://${NODE_IP}:2380
ETCD_LISTEN_CLIENT_URLS=http://${NODE_IP}:2379,http://127.0.0.1:2379
ETCD_INITIAL_ADVERTISE_PEER_URLS=http://${NODE_IP}:2380
ETCD_ADVERTISE_CLIENT_URLS=http://${NODE_IP}:2379
ETCD_INITIAL_CLUSTER=vm01=http://192.168.10.11:2380,vm02=http://192.168.10.12:2380,vm03=http://192.168.10.13:2380
ETCD_INITIAL_CLUSTER_STATE=new
ETCD_INITIAL_CLUSTER_TOKEN=psono-etcd-1
EOF
```

### 6.3 Start and verify  **\[ALL NODES\]**, then check from any one

Start all three within a minute or so of each other; the first member waits for a quorum.

```bash
systemctl enable --now etcd

export ETCDCTL_API=3
EP=http://192.168.10.11:2379,http://192.168.10.12:2379,http://192.168.10.13:2379
etcdctl --endpoints=$EP endpoint health
etcdctl --endpoints=$EP member list
```

All three endpoints must report `healthy`. Etcd here uses plain HTTP inside the cluster network; anyone who can reach port 2379 can rewrite cluster state, so the firewall in section 15 is mandatory. For stricter environments add TLS to etcd and Patroni.

## 7. PostgreSQL 16 and Patroni

Patroni owns PostgreSQL's lifecycle. The default Ubuntu cluster must therefore be removed, and all data lives under `/db`.

### 7.1 Install and clear the default cluster  **\[ALL NODES\]**

```bash
apt -y install postgresql-16 postgresql-client-16 patroni
systemctl disable --now postgresql
pg_dropcluster --stop 16 main

mkdir -p /db/postgresql/16
chown -R postgres:postgres /db/postgresql /db/patroni /db/backup
chmod 700 /db/postgresql/16 /db/patroni
```

### 7.2 Patroni configuration  **\[PER NODE\]**

The four passwords must be **identical on all three nodes**. Only `NODE_NAME` and `NODE_IP` differ.

```bash
NODE_NAME=vm01; NODE_IP=192.168.10.11
PG_SUPER_PW=<postgres_superuser_password>
PG_REPL_PW=<replication_password>
PATRONI_REST_PW=<patroni_rest_password>

cat > /db/patroni/patroni.yml <<EOF
scope: psono-pg
namespace: /service/
name: ${NODE_NAME}

restapi:
  listen: 0.0.0.0:8008
  connect_address: ${NODE_IP}:8008
  authentication:
    username: patroni
    password: ${PATRONI_REST_PW}

etcd3:
  hosts: 192.168.10.11:2379,192.168.10.12:2379,192.168.10.13:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: 'on'
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: 'on'
        max_connections: 200
        password_encryption: scram-sha-256
  initdb:
    - encoding: UTF8
    - data-checksums
    - auth-host: scram-sha-256

postgresql:
  listen: 0.0.0.0:5432
  connect_address: ${NODE_IP}:5432
  data_dir: /db/postgresql/16/data
  bin_dir: /usr/lib/postgresql/16/bin
  pgpass: /db/patroni/pgpass
  authentication:
    superuser:
      username: postgres
      password: ${PG_SUPER_PW}
    replication:
      username: replicator
      password: ${PG_REPL_PW}
  parameters:
    unix_socket_directories: /var/run/postgresql
  pg_hba:
    - local all postgres peer
    - host all postgres 127.0.0.1/32 scram-sha-256
    - host all postgres 192.168.10.11/32 scram-sha-256
    - host all postgres 192.168.10.12/32 scram-sha-256
    - host all postgres 192.168.10.13/32 scram-sha-256
    - host replication replicator 127.0.0.1/32 scram-sha-256
    - host replication replicator 192.168.10.0/24 scram-sha-256
    - host psono psono 192.168.10.0/24 scram-sha-256

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
EOF

chown postgres:postgres /db/patroni/patroni.yml && chmod 600 /db/patroni/patroni.yml

mkdir -p /etc/systemd/system/patroni.service.d
cat > /etc/systemd/system/patroni.service.d/20-config.conf <<'EOF'
[Service]
User=postgres
Group=postgres
ExecStart=
ExecStart=/usr/bin/patroni /db/patroni/patroni.yml
EOF
systemctl daemon-reload
systemctl cat patroni | head -20        # confirm the drop-in is applied
```

Application connections reach PostgreSQL through HAProxy, so PostgreSQL sees them from the node addresses; the `psono` rule therefore covers the node subnet.

### 7.3 Bootstrap the cluster  **start with \[VM01 ONLY\], then the others one by one**

Order matters: the first node initialises the database; the others clone it.

```bash
# VM01
systemctl enable --now patroni
sleep 20; patronictl -c /db/patroni/patroni.yml list     # wait until VM01 shows Leader

# then VM02, wait for it to reach streaming, then VM03
systemctl enable --now patroni
```

Healthy result (from any node):

```bash
patronictl -c /db/patroni/patroni.yml list
```

One `Leader`, one `Sync Standby`, one `Replica`, all `running`, lag 0. Per-node role check used later by HAProxy:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8008/primary    # 200 on the leader, 503 elsewhere
```

Confirm the data really lives on the dedicated disk: `df -h /db` should grow, and `ls /var/lib/postgresql` should hold no cluster data.

## 8. HAProxy

One **identical** `haproxy.cfg` on every node: it binds the VIP addresses (allowed by `ip_nonlocal_bind`) and routes to healthy backends only. It serves three things: HTTPS for Psono, the PostgreSQL leader, and the Redis master.

### 8.1 Install and certificate  **\[ALL NODES\]**

```bash
apt -y install haproxy redis-tools
```

Create `/data/haproxy/certs/psono.pem` on each node: the **existing** certificate chain followed by its private key in one file (reusing the current certificate and DNS name keeps existing browser extensions and clients working).

```bash
cat fullchain.pem privkey.pem > /data/haproxy/certs/psono.pem
chown root:haproxy /data/haproxy/certs/psono.pem && chmod 640 /data/haproxy/certs/psono.pem
```

### 8.2 Configuration  **\[ALL NODES\]** (same file everywhere)

```bash
cat > /etc/haproxy/haproxy.cfg <<'EOF'
global
    log /dev/log local0
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    maxconn 4000
    ssl-default-bind-options ssl-min-ver TLSv1.2

defaults
    log global
    mode http
    option httplog
    option dontlognull
    retries 3
    timeout connect 5s
    timeout client 60s
    timeout server 60s

frontend fe_psono_https
    bind 192.168.10.200:443 ssl crt /data/haproxy/certs/psono.pem alpn h2,http/1.1
    option forwardfor
    http-request set-header X-Forwarded-Proto https
    default_backend be_psono

frontend fe_psono_http
    bind 192.168.10.200:80
    http-request redirect scheme https code 301

backend be_psono
    balance roundrobin
    option httpchk
    http-check send meth GET uri /server/healthcheck/ hdr Host psono.example.com
    http-check expect status 200
    default-server inter 3s fall 3 rise 2
    server vm01 192.168.10.11:10200 check
    server vm02 192.168.10.12:10200 check
    server vm03 192.168.10.13:10200 check

listen pg_primary
    bind 192.168.10.100:5000
    mode tcp
    option tcplog
    timeout client 30m
    timeout server 30m
    option httpchk GET /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server vm01 192.168.10.11:5432 check port 8008
    server vm02 192.168.10.12:5432 check port 8008
    server vm03 192.168.10.13:5432 check port 8008

listen redis_master
    bind 192.168.10.100:6379
    mode tcp
    option tcplog
    timeout client 30m
    timeout server 30m
    option tcp-check
    tcp-check connect
    tcp-check send AUTH\ __REDIS_PW__\r\n
    tcp-check expect string +OK
    tcp-check send PING\r\n
    tcp-check expect string +PONG
    tcp-check send info\ replication\r\n
    tcp-check expect string role:master
    tcp-check send QUIT\r\n
    tcp-check expect string +OK
    default-server inter 2s fall 2 rise 2 on-marked-down shutdown-sessions
    server vm01 192.168.10.11:6379 check
    server vm02 192.168.10.12:6379 check
    server vm03 192.168.10.13:6379 check
EOF

sed -i 's/__REDIS_PW__/<redis_password>/' /etc/haproxy/haproxy.cfg
sed -i 's/psono.example.com/<your real DNS name>/' /etc/haproxy/haproxy.cfg
chmod 640 /etc/haproxy/haproxy.cfg
haproxy -c -f /etc/haproxy/haproxy.cfg
systemctl enable --now haproxy
```

The health-check URL `/server/healthcheck/` is Psono's server health endpoint; confirm it against your image in section 11 and adjust if needed. The `Host` header must match a name allowed in Psono's `ALLOWED_HOSTS`. All backends show `DOWN` until the later components exist; that is expected.

## 9. Keepalived (the two VIPs)  **\[ALL NODES\]**

```bash
apt -y install keepalived
useradd -r -s /usr/sbin/nologin keepalived_script
```

### 9.1 Configuration  **\[PER NODE\]**

| Node | NODE\_NAME | NODE\_IP | PEER1 | PEER2 | APP\_PRIO | DB\_PRIO |
| --- | --- | --- | --- | --- | --- | --- |
| VM01 | vm01 | 192.168.10.11 | 192.168.10.12 | 192.168.10.13 | 150 | 100 |
| VM02 | vm02 | 192.168.10.12 | 192.168.10.11 | 192.168.10.13 | 100 | 150 |
| VM03 | vm03 | 192.168.10.13 | 192.168.10.11 | 192.168.10.12 | 90 | 90 |

```bash
IFACE=ens192                            # from 'ip -br a' in section 3
NODE_NAME=vm01; NODE_IP=192.168.10.11; PEER1=192.168.10.12; PEER2=192.168.10.13
APP_PRIO=150; DB_PRIO=100
KA_PW=<8_char_password>                 # VRRP uses only the first 8 characters; same on all nodes

cat > /etc/keepalived/keepalived.conf <<EOF
global_defs {
    router_id ${NODE_NAME}
    enable_script_security
    script_user keepalived_script
}

vrrp_script chk_haproxy {
    script "/usr/bin/systemctl is-active --quiet haproxy"
    interval 2
    fall 2
    rise 2
}

vrrp_instance VI_APP {
    state BACKUP
    interface ${IFACE}
    virtual_router_id 51
    priority ${APP_PRIO}
    advert_int 1
    unicast_src_ip ${NODE_IP}
    unicast_peer {
        ${PEER1}
        ${PEER2}
    }
    authentication {
        auth_type PASS
        auth_pass ${KA_PW}
    }
    virtual_ipaddress {
        192.168.10.200/24
    }
    track_script {
        chk_haproxy
    }
}

vrrp_instance VI_DB {
    state BACKUP
    interface ${IFACE}
    virtual_router_id 52
    priority ${DB_PRIO}
    advert_int 1
    unicast_src_ip ${NODE_IP}
    unicast_peer {
        ${PEER1}
        ${PEER2}
    }
    authentication {
        auth_type PASS
        auth_pass ${KA_PW}
    }
    virtual_ipaddress {
        192.168.10.100/24
    }
    track_script {
        chk_haproxy
    }
}
EOF

chmod 600 /etc/keepalived/keepalived.conf
systemctl enable --now keepalived
```

The prefix length (`/24`) must match your network. A higher-priority node reclaims its VIP when it returns (a brief second switch); add `nopreempt` to both instances if you prefer to avoid that.

### 9.2 Verify  **\[ALL NODES\]**

```bash
ip -br a | grep -E '192.168.10.(100|200)'    # VM01 holds .200, VM02 holds .100, VM03 neither

# Database path (from any node)
PGPASSWORD=<postgres_superuser_password> psql -h 192.168.10.100 -p 5000 -U postgres -d postgres -c 'select pg_is_in_recovery();'
```

The query must return `f` (you reached the leader). If your firewall is already on, allow VRRP (protocol 112) between nodes.

## 10. Redis and Redis Sentinel (Docker Compose)

Redis and Sentinel run with **host networking**, so Sentinel announces real node addresses instead of container-internal ones. Data stays on `/data`. One node is the initial master (VM01); Sentinel manages every later change.

### 10.1 Files  **\[PER NODE\]**

```bash
NODE_IP=192.168.10.11                    # vm01 .11 / vm02 .12 / vm03 .13
MASTER_IP=192.168.10.11                  # initial master: same on all nodes
REDIS_PW=<redis_password>                # same on all nodes
mkdir -p /data/redis/{data,conf,sentinel}

cat > /data/redis/conf/redis.conf <<EOF
bind ${NODE_IP} 127.0.0.1
port 6379
protected-mode yes
requirepass ${REDIS_PW}
masterauth ${REDIS_PW}
dir /data
appendonly yes
appendfsync everysec
maxmemory 256mb
maxmemory-policy allkeys-lru
EOF

# VM02 and VM03 ONLY: make them replicas of the initial master
echo "replicaof ${MASTER_IP} 6379" >> /data/redis/conf/redis.conf

cat > /data/redis/sentinel/sentinel.conf <<EOF
port 26379
bind ${NODE_IP} 127.0.0.1
dir /data
sentinel announce-ip ${NODE_IP}
sentinel monitor psono-redis ${MASTER_IP} 6379 2
sentinel auth-pass psono-redis ${REDIS_PW}
sentinel down-after-milliseconds psono-redis 5000
sentinel failover-timeout psono-redis 30000
sentinel parallel-syncs psono-redis 1
EOF

# Redis and Sentinel rewrite their own config files, so the container user (uid 999) must own them
chown -R 999:999 /data/redis
chmod 600 /data/redis/conf/redis.conf /data/redis/sentinel/sentinel.conf

cat > /data/redis/compose.yaml <<'EOF'
services:
  redis:
    image: redis:7.4
    container_name: redis
    network_mode: host
    restart: unless-stopped
    command: ['redis-server', '/usr/local/etc/redis/redis.conf']
    volumes:
      - /data/redis/conf:/usr/local/etc/redis
      - /data/redis/data:/data
  sentinel:
    image: redis:7.4
    container_name: redis-sentinel
    network_mode: host
    restart: unless-stopped
    command: ['redis-sentinel', '/data/sentinel.conf']
    volumes:
      - /data/redis/sentinel:/data
    depends_on:
      - redis
EOF
```

### 10.2 Start  **VM01 first, then VM02 and VM03**

```bash
docker compose -f /data/redis/compose.yaml up -d
```

Pin the `redis` image tag to the exact patch version you tested.

### 10.3 Verify  **\[ALL NODES\]**

```bash
docker exec -e REDISCLI_AUTH=$REDIS_PW redis redis-cli info replication | head -5       # VM01: role:master, 2 slaves
docker exec redis-sentinel redis-cli -p 26379 sentinel master psono-redis | head -20    # num-other-sentinels: 2
redis-cli -h 192.168.10.100 -p 6379 -a "$REDIS_PW" ping                                 # via HAProxy: PONG
```

## 11. Psono on Docker Swarm

This section brings up a complete, empty Psono on the cluster. Section 12 then moves your existing data into it. Doing it in this order proves every layer (VIPs, HAProxy, Swarm, PostgreSQL, Redis) before any real data is touched.

### 11.1 Database role and database  **\[ONCE, from any node\]**

```bash
export PGPASSWORD=<postgres_superuser_password>
PSQL='psql -h 192.168.10.100 -p 5000 -U postgres -v ON_ERROR_STOP=1'

$PSQL -d postgres -c "CREATE ROLE psono LOGIN PASSWORD '<psono_db_password>';"
$PSQL -d postgres -c "CREATE DATABASE psono OWNER psono ENCODING 'UTF8';"
$PSQL -d psono -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp"; CREATE EXTENSION IF NOT EXISTS ltree;'
```

Make `psono` the database **owner** (PostgreSQL 15 and later no longer let ordinary users create objects in `public`). Create exactly the extensions your current database uses: on the old server run `\dx` inside the `psono` database and mirror that list.

### 11.2 Configuration files  **\[VM01 ONLY\]**

Copy the **existing** `settings.yaml` and `config.json` from the current server into `/data/psono/` (how to find them is in section 12.1). They carry the encryption keys, so they must not be regenerated. Change only the database and cache blocks:

```yaml
DATABASES:
    default:
        'ENGINE': 'django.db.backends.postgresql_psycopg2'
        'NAME': 'psono'
        'USER': 'psono'
        'PASSWORD': '<psono_db_password>'
        'HOST': '192.168.10.100'
        'PORT': '5000'

CACHE_ENABLE: True
CACHE_REDIS: True
CACHE_REDIS_LOCATION: 'redis://:<redis_password>@192.168.10.100:6379/0'
```

Keep every other value untouched, in particular `SECRET_KEY`, `ACTIVATION_LINK_SECRET`, `DB_SECRET`, `EMAIL_SECRET_SALT`, `PRIVATE_KEY`, `PUBLIC_KEY`, `HOST_URL` and `ALLOWED_HOSTS`. Verify the cache setting names against the Psono documentation for the version you run. The DNS name in `HOST_URL` and `config.json` must remain the one users already use.

```bash
chmod 600 /data/psono/settings.yaml /data/psono/config.json
```

Brand-new install with nothing to migrate: generate the keys instead with `docker run --rm -ti psono/psono-combo:<VERSION> python3 ./psono/manage.py generateserverkeys`.

### 11.3 Swarm secret, config and stack  **\[VM01 ONLY\]**

The secret and config are stored encrypted inside Swarm's Raft log and delivered to whichever node runs the task, so all three nodes always use identical settings. Names carry a version (`_v1`) because Swarm secrets are immutable: to change settings later, create `_v2` and point the stack at it.

```bash
cd /data/psono
docker secret create psono_settings_v1 settings.yaml
docker config create psono_webclient_config_v1 config.json

cat > /data/psono/psono-stack.yml <<'EOF'
services:
  psono:
    image: psono/psono-combo:<VERSION>
    configs:
      - source: psono_webclient_config_v1
        target: /usr/share/nginx/html/config.json
      - source: psono_webclient_config_v1
        target: /usr/share/nginx/html/portal/config.json
    secrets:
      - source: psono_settings_v1
        target: /root/.psono_server/settings.yaml
    ports:
      - target: 80
        published: 10200
        protocol: tcp
        mode: host
    deploy:
      mode: global
      restart_policy:
        condition: any
      update_config:
        parallelism: 1
        delay: 30s
        order: stop-first
        failure_action: rollback

configs:
  psono_webclient_config_v1:
    external: true
secrets:
  psono_settings_v1:
    external: true
EOF
```

Replace `<VERSION>` with the exact image tag your current server runs (`docker inspect` on the old container shows it). If the old server uses the Enterprise image (`psono-combo-enterprise`) or separate server and web-client images, use the matching image here. `mode: global` runs exactly one task per node; `mode: host` publishes port 10200 on the node itself, bypassing Swarm's routing mesh.

### 11.4 Create the schema and deploy  **\[VM01 ONLY\]**

```bash
docker run --rm -v /data/psono/settings.yaml:/root/.psono_server/settings.yaml psono/psono-combo:<VERSION> python3 ./psono/manage.py migrate

docker stack deploy -c /data/psono/psono-stack.yml psono
docker service ls
docker service ps psono_psono          # one Running task on each of vm01, vm02, vm03
```

### 11.5 Verify  **\[ALL NODES\]**, then once through the VIP

```bash
curl -s http://127.0.0.1:10200/server/healthcheck/
curl -s --resolve psono.example.com:443:192.168.10.200 https://psono.example.com/server/healthcheck/
```

Use your real DNS name. Both calls must return a healthy JSON answer. If the path returns 404 on your version, find the correct health URL and update the `http-check` line in `haproxy.cfg` on all nodes (`systemctl reload haproxy`). Then check HAProxy marks all three backends up:

```bash
apt -y install socat
echo 'show stat' | socat stdio /run/haproxy/admin.sock | cut -d, -f1,2,18 | column -s, -t
```

## 12. Migrating the existing Psono data

Principle: freeze the old server, take a consistent dump, restore it into the new database, and start the new cluster with the **same keys** (`settings.yaml`) and the **same DNS name**. Redis holds only cache and is not migrated.

### 12.1 Collect what you need from the old server  (before the window)

```bash
docker ps --format '{{.Names}}  {{.Image}}'                              # Psono image and version
docker inspect <old_psono_container> --format '{{json .Mounts}}' | jq .  # host paths of settings.yaml and config.json
```

Back up both files and the current TLS certificate and key. Record the Psono image tag and where the database lives (a container or the host). Check whether Psono file repositories are used and where their data is stored (finding 8 in section 1).

**Rehearse once.** Run the dump and restore below with a copy of production data, test a login, then repeat for real. The rehearsal costs an hour and removes most cutover risk.

### 12.2 Cutover  (maintenance window)

**On the old server**, freeze writes and dump:

```bash
docker stop <old_psono_container>

# database in a container:
docker exec <old_db_container> pg_dump -U psono -Fc --no-owner --no-acl psono > /tmp/psono.dump
# database on the host instead:
# sudo -u postgres pg_dump -Fc --no-owner --no-acl psono > /tmp/psono.dump

sha256sum /tmp/psono.dump
scp /tmp/psono.dump <user>@192.168.10.11:/data/backup/
```

**On VM01**, check the checksum matches, then replace the empty database with the dump:

```bash
sha256sum /data/backup/psono.dump
docker stack rm psono && sleep 15

export PGPASSWORD=<postgres_superuser_password>
PSQL='psql -h 192.168.10.100 -p 5000 -U postgres -v ON_ERROR_STOP=1'
$PSQL -d postgres -c 'DROP DATABASE psono WITH (FORCE);'
$PSQL -d postgres -c "CREATE DATABASE psono OWNER psono ENCODING 'UTF8';"
$PSQL -d psono -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp"; CREATE EXTENSION IF NOT EXISTS ltree;'

pg_restore -h 192.168.10.100 -p 5000 -U postgres -d psono --no-owner --role=psono /data/backup/psono.dump

docker stack deploy -c /data/psono/psono-stack.yml psono
```

Messages saying an extension "already exists" are harmless because the extensions were created beforehand. Any other error means stop and investigate before continuing.

### 12.3 Validate

1. Compare table row counts on old and new (run `ANALYZE;` in both first):

```bash
psql -d psono -Atc 'select relname, n_live_tup from pg_stat_user_tables order by 1' > counts.txt   # on each side, then diff
```

2. Log in with real accounts (including one with two-factor authentication), open and edit a secret, and test the browser extension and any API or file-repository integrations.
3. Check `docker service ps psono_psono` is stable and `patronictl list` is healthy.

### 12.4 Switch traffic and keep the way back

- Point the DNS name at `192.168.10.200`, or move the old server's IP to the VIP. Keep the TTL low until the cutover is done.
- **Do not delete the old server.** Leave it stopped (not deleted) for at least two weeks.
- **Rollback** within the window: `docker stack rm psono` on VM01, start the old container, point DNS back. Data changed on the new cluster after cutover would then need to be re-exported, so decide quickly.

## 13. Backup and restore

Two things must be recoverable: the **database** and the **keys and configuration** (`settings.yaml` holds the encryption keys; without them a database backup is unreadable). Copies on the same VM are not backups: the script below writes locally to `/data/backup`, and you must also copy them **off the cluster** (a backup server, object storage or tape).

### 13.1 Backup script  **\[ALL NODES\]**

Each node takes its own copy from the current leader through the Database VIP, so three copies exist and no single node is a dependency.

```bash
openssl rand -hex 32 > /root/.backup-passphrase && chmod 600 /root/.backup-passphrase
echo '192.168.10.100:5000:psono:postgres:<postgres_superuser_password>' > /root/.pgpass && chmod 600 /root/.pgpass

cat > /usr/local/sbin/psono-backup.sh <<'EOF'
#!/bin/bash
set -euo pipefail
STAMP=$(date +%Y%m%d-%H%M%S)
DEST=/data/backup/psono
KEEP_DAYS=14
mkdir -p "$DEST" && chmod 700 "$DEST"
export PGPASSFILE=/root/.pgpass

# 1. database dump, always from the current leader
pg_dump -h 192.168.10.100 -p 5000 -U postgres -Fc --no-owner psono > "$DEST/psono-db-$STAMP.dump"
pg_restore -l "$DEST/psono-db-$STAMP.dump" > /dev/null      # sanity check: the dump is readable

# 2. keys and configuration, encrypted
FILES=""
for p in /data/psono /data/haproxy /etc/haproxy /etc/keepalived /db/patroni/patroni.yml \
         /data/redis/compose.yaml /data/redis/conf /etc/docker/daemon.json /etc/default/etcd; do
  [ -e "$p" ] && FILES="$FILES $p"
done
tar -czf - $FILES | gpg --batch --yes --symmetric --cipher-algo AES256 \
    --passphrase-file /root/.backup-passphrase -o "$DEST/psono-config-$STAMP.tar.gz.gpg"

find "$DEST" -type f -mtime +$KEEP_DAYS -delete
EOF
chmod 700 /usr/local/sbin/psono-backup.sh
/usr/local/sbin/psono-backup.sh && ls -lh /data/backup/psono/        # run once by hand
```

### 13.2 Schedule  **\[PER NODE\]**

Stagger the start so the three nodes do not dump at the same moment (minute `30` on VM01, `40` on VM02, `50` on VM03):

```bash
echo '30 2 * * * root /usr/local/sbin/psono-backup.sh >> /var/log/psono-backup.log 2>&1' > /etc/cron.d/psono-backup
```

Add your off-cluster copy to the same job (for example `rsync -a /data/backup/psono/ backup-host:/backups/psono/`). Monitor that a new file appears every night.

**Keep the backup passphrase outside Psono.** If the passphrase lives only inside the password manager that you are trying to restore, you cannot get to it. Store it in a sealed envelope, a separate vault, or with a second administrator.

### 13.3 Restore procedures

**Database only** (corruption, bad change): create an empty database exactly as in section 12.2 (drop, create, extensions), then:

```bash
pg_restore -h 192.168.10.100 -p 5000 -U postgres -d psono --no-owner --role=psono /data/backup/psono/<file>.dump
```

Stop the stack first (`docker stack rm psono`) and redeploy afterwards.

**Configuration and keys:**

```bash
gpg --batch --passphrase-file /root/.backup-passphrase -d /data/backup/psono/<file>.tar.gz.gpg | tar -xz -C /
```

**Whole-cluster disaster:** rebuild three VMs with sections 3 to 10, restore the configuration archive, recreate the Swarm secret and config from the restored `settings.yaml` and `config.json` (section 11.3), create the database and restore the dump (section 12.2), then deploy the stack. **Test this at least quarterly** on a scratch environment: an untested backup is only a hope.

The optional step up is continuous WAL archiving with pgBackRest, which allows point-in-time recovery between nightly dumps.

## 14. High availability and failover testing

Run these in a maintenance window before go-live and repeat after every major change. Open two probe terminals on a machine **outside** the cluster first:

```bash
# Probe 1: application path
while true; do printf '%s ' "$(date +%T)"; curl -s -o /dev/null -w '%{http_code}\n' --max-time 2 --resolve psono.example.com:443:192.168.10.200 https://psono.example.com/server/healthcheck/; sleep 1; done

# Probe 2: database path (shows which node answers)
while true; do printf '%s ' "$(date +%T)"; PGPASSWORD=<postgres_superuser_password> psql -h 192.168.10.100 -p 5000 -U postgres -d postgres -Atc 'select inet_server_addr()' || echo FAIL; sleep 1; done
```

| # | Scenario | Action | Expected result |
| --- | --- | --- | --- |
| 1 | Psono task dies | `docker kill $(docker ps -q -f name=psono_psono)` on one node | Swarm restarts it; HAProxy skips that node; probe 1 sees at most a few failed requests |
| 2 | HAProxy fails on the Application VIP holder | `systemctl stop haproxy` on VM01, then start it again | `192.168.10.200` moves to VM02 within about 5 seconds; returns to VM01 after restart |
| 3 | Node with both VIPs goes down | Reboot the VM holding a VIP | VIP moves; users keep working; node rejoins everything on boot |
| 4 | Planned database switchover | `patronictl -c /db/patroni/patroni.yml switchover --leader <current> --candidate <other> --force` | New leader in seconds; probe 2 shows the new address after a short gap |
| 5 | Unplanned database failure | `systemctl stop patroni` on the leader (then, as a harsher test, power off that VM from the hypervisor) | The synchronous standby is promoted within roughly the Patroni TTL (about 30 seconds); no committed data lost. Afterwards `patronictl list` shows the old leader rejoining as replica (use `patronictl reinit psono-pg <node>` if it does not) |
| 6 | Redis master fails | `docker stop redis` on the master node | Sentinel promotes a replica in about 5 to 10 seconds; `192.168.10.100:6379` follows; Psono keeps serving. The old master rejoins as a replica on restart |
| 7 | One etcd member lost | `systemctl stop etcd` on one node | No impact; restart it afterwards |
| 8 | Two etcd members lost (**expected outage**) | Stop etcd on two nodes | Patroni demotes the primary: the database becomes read-only until etcd quorum returns. This is by design; confirm the team knows the recovery step (start etcd again) |
| 9 | One Swarm manager lost | Reboot one node | `docker node ls` still works; the other two keep quorum |
| 10 | Complete node loss | Power off VM01 (VIP holder and probably a leader) | Within about 30 to 40 seconds a real browser login and saving a secret both succeed. Power it on and confirm it heals itself |
| 11 | Backup restore | Section 13.3 on a scratch environment | A working copy of Psono with real data |

After **every** test, confirm the cluster is fully healthy again before the next one:

```bash
patronictl -c /db/patroni/patroni.yml list                   # 1 Leader, 1 Sync Standby, 1 Replica, all running
docker node ls && docker service ps psono_psono              # all Ready; 3 Running tasks
ip -br a | grep -E '192.168.10.(100|200)'                    # each VIP on exactly one node
docker exec redis-sentinel redis-cli -p 26379 sentinel master psono-redis | head -8
etcdctl --endpoints=$EP endpoint health                       # 3 healthy (EP as in section 6.3)
```

**Acceptance:** each scenario above recovers by itself (except 8), with user-visible interruption of well under a minute and no data loss.

## 15. Firewall and operations

### 15.1 Firewall  **\[ALL NODES\]**

Apply this **after** everything above works, and keep one SSH session open while testing. Replace `<ADMIN_NET>` with the network your administrators connect from.

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow from <ADMIN_NET> to any port 22 proto tcp
ufw allow 80,443/tcp                                          # Application VIP, users

for ip in 192.168.10.11 192.168.10.12 192.168.10.13; do      # cluster peers
  ufw allow from $ip to any port 2377,7946,2379,2380,5432,8008,6379,26379,10200 proto tcp
  ufw allow from $ip to any port 7946,4789 proto udp
done
# containers (Psono tasks) reach the Database VIP on this node
ufw allow from 172.16.0.0/12 to any port 5000,6379 proto tcp

# VRRP (IP protocol 112) is not a ufw keyword: add it to the first COMMIT block of before.rules
sed -i '0,/^COMMIT/s//-A ufw-before-input -p 112 -s 192.168.10.0\/24 -j ACCEPT\nCOMMIT/' /etc/ufw/before.rules
ufw enable && ufw status verbose
```

If your Docker address pools differ from `172.16.0.0/12`, use the actual range from `docker network inspect docker_gwbridge`.

**Docker bypasses ufw for published ports**, so ufw does not protect port 10200. Restrict it with the `DOCKER-USER` chain through a boot-time unit:

```bash
cat > /usr/local/sbin/docker-user-fw.sh <<'EOF'
#!/bin/bash
iptables -F DOCKER-USER
for ip in 192.168.10.11 192.168.10.12 192.168.10.13; do
  iptables -A DOCKER-USER -s $ip -p tcp -m conntrack --ctorigdstport 10200 --ctdir ORIGINAL -j ACCEPT
done
iptables -A DOCKER-USER -p tcp -m conntrack --ctorigdstport 10200 --ctdir ORIGINAL -j DROP
iptables -A DOCKER-USER -j RETURN
EOF
chmod 700 /usr/local/sbin/docker-user-fw.sh

cat > /etc/systemd/system/docker-user-fw.service <<'EOF'
[Unit]
Description=Restrict Psono port 10200 to cluster nodes
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/docker-user-fw.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now docker-user-fw
```

This script replaces all existing `DOCKER-USER` rules. Prove it works: from a non-cluster machine, `curl http://<node-ip>:10200/` must time out, while `https://psono.example.com` still works.

### 15.2 Day-two operations

- **Upgrading Psono:** change the image tag in the stack file; run `manage.py migrate` once with the new image (as in 11.4) before the rolling update; then `docker stack deploy`. Swarm updates one node at a time and rolls back automatically on failure. Take a fresh backup first.
- **Changing Psono settings:** create a new versioned secret (`psono_settings_v2`), reference it in the stack file, redeploy, then remove the old secret.
- **OS patching:** one node at a time. For the database leader, run a `patronictl switchover` first; wait for `patronictl list` to be healthy before touching the next node.
- **Replacing a failed node:** build it with sections 3 to 5, join Swarm, add it to etcd (`etcdctl member remove` / `member add`), then start Patroni (it clones from the leader) and Redis (Sentinel adopts it).
- **Monitor at least:** `patronictl list` health, HAProxy backend states, Keepalived VIP ownership, disk use of `/data` and `/db`, certificate expiry, Redis and Sentinel status, and the nightly backup file appearing off-cluster.
- **Optional hardening:** TLS between nodes for etcd and Patroni; SSH keys only; automatic security updates with staggered reboots.

### 15.3 Go-live checklist

1. Scenarios 1 to 11 in section 14 passed.
2. Restore rehearsal passed; backup copies exist off-cluster; the passphrase is stored outside Psono.
3. Old server stopped but preserved; rollback steps understood.
4. DNS points at `192.168.10.200`; certificate valid and monitored.
5. Firewall enabled and checked from outside the cluster.
6. Monitoring and alerting active.
