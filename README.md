# Tantor — Kafka Cluster Manager

Deploy, manage, and secure Apache Kafka clusters from a single web UI.
Install on one Linux server, point it at your machines, deploy production Kafka in minutes.

```
  Your Browser ──▶ http://<tantor-ip>
                         │
              ┌──────────▼──────────┐
              │    Tantor Server    │
              │  (any Linux machine) │
              └──┬───────┬───────┬──┘
                 │ SSH   │ SSH   │ SSH
          ┌──────▼──┐ ┌──▼──────┐ ┌▼────────┐
          │ Kafka 1 │ │ Kafka 2 │ │ Kafka 3  │
          │ Broker  │ │ Broker  │ │ Broker   │
          └─────────┘ └─────────┘ └──────────┘
```

---

## Install

**Three commands. No git, no Node.js, no build tools needed.**

```bash
curl -LO https://github.com/jimmy-fb/tantor-release/releases/download/v1.0.0/tantor-1.0.0-linux.tar.gz
tar xzf tantor-1.0.0-linux.tar.gz
cd tantor-1.0.0 && sudo ./install.sh
```

Open `http://<your-server-ip>` → Login: **admin / admin**

---

## Supported Operating Systems

| OS | Versions |
|----|----------|
| Ubuntu | 20.04, 22.04, 24.04 |
| Debian | 11, 12 |
| RHEL | 8, 9 |
| CentOS Stream | 8, 9 |
| Rocky Linux | 8, 9 |
| AlmaLinux | 8, 9 |
| Oracle Linux | 8, 9 |
| Amazon Linux | 2023 |

---

## What You Need

### Tantor Server (where you install Tantor)

| | Minimum |
|---|---------|
| RAM | 4 GB |
| Disk | 20 GB |
| CPU | 2 cores |
| Network | SSH access to Kafka nodes |
| Port | 80 (web UI) |

> The installer handles all dependencies automatically — Python 3, Nginx, Ansible, etc.

### Kafka Nodes (where Kafka runs)

| | Minimum | Recommended |
|---|---------|-------------|
| RAM | 4 GB | 8 GB+ |
| Disk | 50 GB | Based on retention |
| CPU | 2 cores | 4 cores |
| Java | Installed by Tantor during deployment | |
| SSH | Accessible from Tantor server | |
| Ports | 22, 9092, 9093 | |

---

## Deploy a Kafka Cluster

After installing Tantor, open the web UI:

### Step 1 — Add Hosts

Go to **Hosts → Add Host**. For each server:
- Enter IP address, SSH user, and credentials (password or SSH key)
- Click **Test Connection** to verify

### Step 2 — Create Cluster

Go to **Clusters → Create Cluster**:
- Name your cluster
- Select Kafka version and KRaft mode
- Assign broker/controller roles to your hosts

### Step 3 — Deploy

Click **Deploy**. Tantor handles everything:
- Installs Java on each node
- Uploads Kafka binaries
- Generates per-node configs
- Formats KRaft storage
- Starts Kafka as a systemd service
- Streams live logs to your browser

### Step 4 — Manage

From the UI you can:

| Feature | What it does |
|---------|-------------|
| **Topics** | Create, configure, manage partitions and replication |
| **Consumer Groups** | Monitor lag, offsets, members |
| **Broker Config** | Modify settings with audit trail and rollback |
| **ACLs** | Access control lists for topics and groups |
| **SASL Users** | SCRAM-SHA authentication management |
| **Rolling Restart** | Zero-downtime broker restarts |
| **Upgrades** | Version upgrades across the cluster |
| **Monitoring** | Prometheus + Grafana dashboards |
| **ksqlDB** | SQL console for stream processing |
| **Kafka Connect** | Data integration connectors |
| **Cluster Linking** | MirrorMaker 2 replication |
| **Security Scan** | VAPT vulnerability assessment |

---

## Air-Gapped Environments

If your servers have no internet access, copy the Kafka binary to Tantor first:

```bash
# On a machine with internet
curl -O https://downloads.apache.org/kafka/3.7.0/kafka_2.13-3.7.0.tgz

# Copy to Tantor server
scp kafka_2.13-3.7.0.tgz user@tantor-server:/var/lib/tantor/repo/kafka/
sudo chown tantor:tantor /var/lib/tantor/repo/kafka/kafka_2.13-3.7.0.tgz
```

---

## CLI Tool

```bash
tantorctl status           # Service status
tantorctl health           # API health check
tantorctl start / stop     # Control services
tantorctl restart          # Restart services
tantorctl logs             # View logs (backend|nginx|error|all)
tantorctl backup           # Backup database
tantorctl restore <file>   # Restore from backup
tantorctl reset-password   # Reset admin password to 'admin'
tantorctl version          # Show version and paths
```

---

## Ports Reference

| Port | Service | Direction |
|------|---------|-----------|
| 80 | Tantor Web UI | Browser → Tantor |
| 22 | SSH | Tantor → Kafka nodes |
| 9092 | Kafka Broker | Apps → Kafka |
| 9093 | KRaft Controller | Kafka ↔ Kafka |
| 8088 | ksqlDB | Apps → ksqlDB (optional) |
| 8083 | Kafka Connect | Apps → Connect (optional) |

---

## Uninstall

```bash
sudo ./install.sh --uninstall
```

Removes Tantor. Data is preserved at `/var/lib/tantor/`.
Running Kafka clusters are **not affected**.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Can't reach UI | `tantorctl status` — then `tantorctl start` |
| Port 80 in use | Edit `/etc/nginx/sites-enabled/tantor.conf` |
| SSH to host fails | Check firewall, verify with `ssh -i key user@ip` |
| Deployment stuck | `tantorctl logs backend` to see errors |
| Permission denied on nodes | Add `echo "user ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/tantor` |
| Forgot password | `tantorctl reset-password` |

---

## License

MIT
