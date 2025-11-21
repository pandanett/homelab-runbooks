# Grafana – Install on docker01 – Runbook

This runbook describes how to deploy Grafana in Docker on a host `docker01`, front it with Traefik, and use Prometheus as a data source.

It covers:

- Grafana container on `docker01`
- Traefik routing on `grafana.example.lan`
- First-time login and Prometheus data source setup
- Basic dashboards for `docker01` and `pve01`

> Replace hostnames, domains and IP addresses with values that match your own environment.

---

## 0. Prerequisites

You already have:

- Host: `docker01` (Ubuntu Server with a regular sudo user, e.g. `admin`)
- Docker and `docker compose` installed on `docker01`  
  (see `installer-docker.md` or equivalent)
- Traefik running and using an **external** Docker network named `traefik`  
  (see your Traefik install runbook)
- Prometheus running on the same host, e.g. in `~/docker/monitoring`  
  (see your Prometheus install runbook)
- Internal DNS (e.g. AdGuard) resolving:
  - `grafana.example.lan` → IP of `docker01` (for example `192.168.50.30`)

All commands below are run on `docker01` as your normal user (e.g. `admin`).

---

## 1. Directory Layout

Grafana is deployed alongside Prometheus under `~/docker/monitoring`:

```text
~/docker/monitoring/
  ├─ docker-compose.yml   # Prometheus + Grafana
  └─ prometheus/
      └─ prometheus.yml
```

If the directory does not exist yet:

```bash
mkdir -p ~/docker/monitoring
cd ~/docker/monitoring
```

---

## 2. Docker Compose Configuration

Grafana lives in `~/docker/monitoring/docker-compose.yml`, together with Prometheus.

Open or create the compose file:

```bash
cd ~/docker/monitoring
nano docker-compose.yml
```

Example combined Prometheus + Grafana stack:

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - "./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro"
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
    networks:
      - traefik
    ports:
      - "9090:9090"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.prometheus.rule=Host(`prometheus.example.lan`)"
      - "traefik.http.routers.prometheus.entrypoints=http"
      - "traefik.http.services.prometheus.loadbalancer.server.port=9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    networks:
      - traefik
    environment:
      - GF_SERVER_ROOT_URL=http://grafana.example.lan
      - GF_SERVER_DOMAIN=grafana.example.lan
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - "grafana-data:/var/lib/grafana"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.grafana.rule=Host(`grafana.example.lan`)"
      - "traefik.http.routers.grafana.entrypoints=http"
      - "traefik.http.services.grafana.loadbalancer.server.port=3000"
    restart: unless-stopped

networks:
  traefik:
    external: true

volumes:
  grafana-data:
```

Notes:

- `GF_SERVER_ROOT_URL` / `GF_SERVER_DOMAIN` are set to `grafana.example.lan` so redirects and logins work correctly behind Traefik.
- Default admin credentials on first start: `admin` / `admin`.  
  You will be forced to change the password on first login.

If you are using HTTPS and ACME with Traefik, you can later switch the Grafana router to:

- EntryPoint `https`
- TLS enabled
- `tls.certresolver=...` for your ACME resolver

following your Traefik HTTPS runbook.

---

## 3. Start / Restart Grafana

From `~/docker/monitoring`:

```bash
docker compose up -d
```

To restart only Grafana later:

```bash
cd ~/docker/monitoring
docker compose restart grafana
```

Check that the container is running:

```bash
docker ps | grep grafana
```

---

## 4. DNS Setup

In your internal DNS (e.g. AdGuard), create a record:

- Domain: `grafana.example.lan`
- Answer: IP of `docker01` (for example `192.168.50.30`)

Test from a client (Windows PowerShell example):

```powershell
nslookup grafana.example.lan
```

You should see:

```text
Address: 192.168.50.30
```

(or the IP of your Docker host).

---

## 5. First Login to Grafana

In a browser on a client that uses your internal DNS:

```text
http://grafana.example.lan
```

Default credentials:

- Username: `admin`
- Password: `admin`

Grafana will immediately ask you to change the password.  
Choose a strong one and store it in your password manager (e.g. KeePassXC).

---

## 6. Configure Prometheus as a Data Source

After logging into Grafana:

1. Go to **Connections → Data sources**  
   (or **Configuration → Data sources**, depending on Grafana version).
2. Click **Add data source**.
3. Select **Prometheus**.
4. Set:
   - **Name:** `Prometheus`
   - **URL:** `http://prometheus:9090`
5. Scroll down and click **Save & test**.

You should see: **“Data source is working”**.

Grafana now talks to Prometheus over the shared Docker network (`traefik` in this example, or another internal network if you prefer).

---

## 7. Basic Dashboards

Below are example queries for host-level dashboards using node_exporter metrics.

Replace `job="docker01"` / `job="pve01"` with the labels used in your Prometheus configuration.

### 7.1 Dashboard for docker01

Create a new dashboard:

1. Go to **Dashboards → New → New dashboard**.
2. Add a first panel:

**Status panel**

- Visualization: **Stat**
- Query:

  ```promql
  up{job="docker01"}
  ```

- Value mappings:
  - `1 → Healthy`
  - `0 → Down`

**CPU usage (%):**

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{job="docker01",mode="idle"}[5m])
  ) * 100
)
```

**Memory usage (% used):**

```promql
(1 -
  node_memory_MemAvailable_bytes{job="docker01"}
    /
  node_memory_MemTotal_bytes{job="docker01"}
) * 100
```

**Disk usage (% used, ext4/xfs):**

```promql
100 - (
  sum by (instance) (
    node_filesystem_avail_bytes{job="docker01", fstype=~"ext4|xfs"}
  )
  /
  sum by (instance) (
    node_filesystem_size_bytes{job="docker01", fstype=~"ext4|xfs"}
  ) * 100
)
```

**Network panels (interface `ens18`):**

Receive (bits/s):

```promql
rate(node_network_receive_bytes_total{job="docker01",device="ens18"}[5m]) * 8
```

Transmit (bits/s):

```promql
rate(node_network_transmit_bytes_total{job="docker01",device="ens18"}[5m]) * 8
```

Save the dashboard as something like `docker01`.

### 7.2 Dashboard for pve01

Duplicate the `docker01` dashboard and adjust:

- Replace `job="docker01"` → `job="pve01"` in all queries.
- For network panels, use the interface name Proxmox exports (often `vmbr0` or `eno1`):

Examples:

**Status:**

```promql
up{job="pve01"}
```

**CPU:**

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{job="pve01",mode="idle"}[5m])
  ) * 100
)
```

**Memory:**

```promql
(1 -
  node_memory_MemAvailable_bytes{job="pve01"}
    /
  node_memory_MemTotal_bytes{job="pve01"}
) * 100
```

**Disk:**

```promql
100 - (
  sum by (instance) (
    node_filesystem_avail_bytes{job="pve01", fstype=~"ext4|xfs"}
  )
  /
  sum by (instance) (
    node_filesystem_size_bytes{job="pve01", fstype=~"ext4|xfs"}
  ) * 100
)
```

Save this dashboard as `pve01`.

---

## 8. Upgrading Grafana

To upgrade Grafana to the latest image:

```bash
cd ~/docker/monitoring
docker compose pull grafana
docker compose up -d grafana
```

Verify afterwards that:

- `http://grafana.example.lan` is reachable
- Your dashboards and data source configurations still work

If you use persistent volume `grafana-data`, your dashboards and settings should survive container upgrades.

---

With this runbook you can reinstall or recreate Grafana on `docker01`, connected to Prometheus and exposed via Traefik and internal DNS.
