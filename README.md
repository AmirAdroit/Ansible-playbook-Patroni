# Patroni Ansible

Ansible automation for deploying a highly available PostgreSQL cluster using **Patroni**, **etcd**, and **HAProxy** on Debian/Ubuntu.

## Architecture

```
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│      server1        │  │      server2        │  │      server3        │
│  192.168.2.210      │  │  192.168.2.211      │  │  192.168.2.212      │
│                     │  │                     │  │                     │
│  ┌───────────────┐  │  │  ┌───────────────┐  │  │  ┌───────────────┐  │
│  │     etcd      │  │  │  │     etcd      │  │  │  │     etcd      │  │
│  ├───────────────┤  │  │  ├───────────────┤  │  │  ├───────────────┤  │
│  │ Patroni + PG  │  │  │  │ Patroni + PG  │  │  │  │ Patroni + PG  │  │
│  ├───────────────┤  │  │  ├───────────────┤  │  │  ├───────────────┤  │
│  │   HAProxy     │  │  │  │   HAProxy     │  │  │  │   HAProxy     │  │
│  └───────────────┘  │  │  └───────────────┘  │  │  └───────────────┘  │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

- **etcd** (3 nodes) -- Distributed consensus store for Patroni leader election
- **Patroni** (3 nodes) -- PostgreSQL HA orchestrator managing primary/replica failover
- **HAProxy** (3 nodes) -- TCP load balancer with health-checked backends

### Load Balancer Endpoints

| Port | Purpose | Backend |
|------|---------|---------|
| 5000 | Write (primary) | Patroni leader via `/primary` health check |
| 5001 | Read (replicas) | Patroni replicas via `/replica` health check |
| 7000 | HAProxy stats dashboard | `admin:admin` |

## Prerequisites

- **OS:** Debian 12+ or Ubuntu 22.04+
- **Python:** 3.10+
- **SSH:** Key-based access to all nodes from the control machine
- **Control machine:** `apt` and `pip3` available

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure inventory

Edit `inventory/production/hosts.yml` with your server IPs and SSH settings.

Edit `inventory/production/group_vars/all.yml`:

```yaml
pg_version: "16"
patroni_superuser_password: "your_secure_password"
patroni_replication_password: "your_rep_password"
patroni_rewind_password: "your_rewind_password"
patroni_scope: "postgres-cluster"
private_interface: "ens160"  # Must match your private NIC name
```

> **Security:** Encrypt secrets with Ansible Vault before deploying:
> ```bash
> ansible-vault encrypt inventory/production/group_vars/all.yml
> ```

### 3. Deploy the cluster

```bash
ansible-playbook playbooks/site.yml
```

With vault-encrypted secrets:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

### 4. Verify

```bash
# Check Patroni status on any node
curl http://192.168.2.210:8008/cluster

# Check HAProxy stats
curl http://192.168.2.210:7000/
# Login: admin:admin

# Connect to PostgreSQL via write endpoint
psql -h 192.168.2.210 -p 5000 -U postgres

# Connect via read endpoint (load-balanced replicas)
psql -h 192.168.2.210 -p 5001 -U postgres
```

## Playbooks

| Playbook | Description |
|----------|-------------|
| `playbooks/site.yml` | Full deployment (common, etcd, postgresql, patroni, haproxy) |
| `playbooks/reset_cluster.yml` | Hard reset -- wipes etcd + PG data, re-bootstraps cluster |
| `playbooks/nuke.yml` | Nuclear option -- removes all packages, data, and config |

### Running specific roles with tags

```bash
# Only reconfigure HAProxy
ansible-playbook playbooks/site.yml --tags haproxy

# Only update Patroni config
ansible-playbook playbooks/site.yml --tags patroni,config

# Only install packages
ansible-playbook playbooks/site.yml --tags packages
```

### Available tags

| Tag | Roles |
|-----|-------|
| `common` | System dependencies, softdog watchdog |
| `etcd` | etcd install, config, service |
| `postgresql` | PostgreSQL apt repo, binaries |
| `patroni` | Patroni pip install, config, systemd service |
| `haproxy` | HAProxy install, config, service |

## Project Structure

```
patroni-ansible/
├── ansible.cfg                    # Ansible configuration
├── requirements.txt               # Python dependencies
├── inventory/
│   └── production/
│       ├── hosts.yml              # Server inventory
│       └── group_vars/
│           └── all.yml            # Cluster-wide variables
├── playbooks/
│   ├── site.yml                   # Main deployment playbook
│   ├── reset_cluster.yml          # Hard reset playbook
│   └── nuke.yml                   # Full teardown playbook
└── roles/
    ├── common/                    # System dependencies
    ├── etcd/                      # etcd cluster
    ├── postgresql_binaries/       # PostgreSQL installation
    ├── patroni/                   # Patroni HA orchestrator
    └── haproxy/                   # Load balancer
```

## Customization

### PostgreSQL version

Set `pg_version` in `inventory/production/group_vars/all.yml`:

```yaml
pg_version: "17"  # Supports 16, 17
```

### Network interface

The `private_interface` variable must match the NIC name used for inter-node communication:

```bash
# Find your private interface name
ip -br addr
```

### HAProxy credentials

Change the stats dashboard password in `roles/haproxy/templates/haproxy.cfg.j2`:

```
stats auth your_user:your_password
```

## Troubleshooting

### Services won't start

```bash
# Check Patroni logs
journalctl -u patroni -f

# Check etcd health
etcdctl endpoint health --cluster

# Check HAProxy status
systemctl status haproxy
```

### Cluster won't form

```bash
# Verify etcd quorum
etcdctl member list

# Check Patroni leader
curl http://<any-node>:8008/leader

# Check all nodes see each other
curl http://<any-node>:8008/cluster
```

### Full reset

```bash
# Reset cluster data (preserves packages)
ansible-playbook playbooks/reset_cluster.yml

# Nuclear option (removes everything)
ansible-playbook playbooks/nuke.yml

# Then redeploy
ansible-playbook playbooks/site.yml
```

## License

MIT
