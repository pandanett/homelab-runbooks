# Prometheus – Install on docker01 – Runbook

This runbook describes how to set up Prometheus in Docker on a host `docker01` as part of a monitoring stack.

It covers:

- Running Prometheus in Docker on `docker01`
- A basic `prometheus.yml` with static scrape targets
- Traefik integration via `prometheus.example.lan`
- How to add new nodes later

> Replace hostnames, domains and IP addresses with values that match your own environment.

---

## 0. Prerequisites

You already have:

- Host: `docker01` (Ubuntu Server, with a regular sudo user, e.g. `admin`)
- Docker and `docker compose` installed on `docker01`
- An external Docker network used by Traefik, for example:

  ```bash
  docker network create traefik
  ```

- Traefik already running on `docker01`, attached to that `traefik` network
- Internal DNS (for example AdGuard) resolving:
  - `docker01.example.lan` → `192.168.50.30`
  - `prometheus.example.lan` → `192.168.50.30` (we will rely on this later)

All commands below are run on `docker01` as a regular user (e.g. `admin`), with sudo.

Example:

```bash
ssh admin@docker01.example.lan
```

---

## 1. Directory Layout for Monitoring

The monitoring stack lives under `~/docker/monitoring` on `docker01`.

Create the directories:

```bash
mkdir -p ~/docker/monitoring/prometheus
cd ~/docker/monitoring
```

Expected structure:

```text
~/docker/monitoring/
  ├─ docker-compose.yml     # Prometheus stack
  └─ prometheus/
      └─ prometheus.yml     # Prometheus configuration
```

---

## 2. Prometheus Configuration (prometheus.yml)

Create or edit `~/docker/monitoring/prometheus/prometheus.yml`:

```bash
cd ~/docker/monitoring/prometheus
nano prometheus.yml
```

Example configuration with jobs for Prometheus itself, `docker01` and `pve01`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "docker01"
    static_configs:
      - targets: ["192.168.50.30:9100"]

  - job_name: "pve01"
    static_configs:
      - targets: ["192.168.50.2:9100"]
```

Notes:

- `prometheus:9090` works because the container will be named `prometheus` and runs on the same Docker network.
- `192.168.50.30:9100` and `192.168.50.2:9100` are the node_exporter endpoints on `docker01` and `pve01`.
- New nodes are added by copying a `job_name` block and changing the name/IP.

Example for a new node `netbox01`:

```yaml
  - job_name: "netbox01"
    static_configs:
      - targets: ["192.168.50.10:9100"]
```

Save and exit when you are done.

---

## 3. Docker Compose for Prometheus

Prometheus is defined in `~/docker/monitoring/docker-compose.yml`.

Create or edit the file:

```bash
cd ~/docker/monitoring
nano docker-compose.yml
```

Content:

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

networks:
  traefik:
    external: true
```

Notes:

- `networks.traefik.external: true` means the Docker network `traefik` **must already exist** (created as part of your Traefik setup).
- Prometheus is reachable:
  - Directly: `http://docker01.example.lan:9090`
  - Through Traefik: `http://prometheus.example.lan`

Grafana can be added later in its own runbook and use Prometheus as a data source.

---

## 4. Start / Restart Prometheus

From `~/docker/monitoring`:

```bash
docker compose up -d
```

To restart Prometheus after changing `prometheus.yml`:

```bash
cd ~/docker/monitoring
docker compose restart prometheus
```

Check that the container is running:

```bash
docker ps | grep prometheus
```

---

## 5. DNS Setup

In your internal DNS (e.g. AdGuard), add a DNS record:

- Domain: `prometheus.example.lan`
- Answer: `192.168.50.30` (IP of `docker01`)

Verify from a client (Windows PowerShell example):

```powershell
nslookup prometheus.example.lan
```

You should see:

```text
Address: 192.168.50.30
```

(or whatever IP you use for `docker01`).

---

## 6. Verify Prometheus

### 6.1. Prometheus Web UI

From a client on your LAN or VPN:

```text
http://prometheus.example.lan
```

You should see the Prometheus web UI.

### 6.2. Targets Page

In the Prometheus UI:

- Go to **Status → Targets**
- You should see at least these jobs with state **UP**:
  - `prometheus`
  - `docker01`
  - `pve01`

### 6.3. Quick API Test

On `docker01`:

```bash
curl -s "http://localhost:9090/api/v1/query?query=up"
```

You should get JSON output with `up` metrics for your jobs.

---

## 7. Register Prometheus in NetBox (Optional)

If you use NetBox for documentation, you can create Application Services on `docker01` for Prometheus:

1. **Direct Prometheus UI**
   - Name: `prometheus-http`
   - Protocol: `TCP`
   - Port: `9090`
   - IP: `192.168.50.30/24`
   - Description: e.g. `Prometheus UI at http://docker01.example.lan:9090 (internal use only).`

2. **Via Traefik**
   - Name: `prometheus.example.lan`
   - Protocol: `TCP`
   - Port: `80`
   - IP: `192.168.50.30/24`
   - Description: e.g. `prometheus.example.lan via Traefik on docker01 → Prometheus on port 9090.`

---

## 8. Common Tasks

### 8.1. Add a New Node

1. Install node_exporter on the new host.
2. Test from `docker01`:

   ```bash
   curl http://<ip-of-new-node>:9100/metrics
   ```

   You should see metric output.

3. Add a new job in `prometheus.yml`, for example:

   ```yaml
   - job_name: "newnode"
     static_configs:
       - targets: ["192.168.50.40:9100"]
   ```

4. Restart Prometheus:

   ```bash
   cd ~/docker/monitoring
   docker compose restart prometheus
   ```

5. Confirm in the Prometheus UI under **Status → Targets** that the new job is `UP`.

### 8.2. Upgrade Prometheus

To upgrade Prometheus to the latest image:

```bash
cd ~/docker/monitoring
docker compose pull prometheus
docker compose up -d prometheus
```

Verify afterwards that the web UI is reachable and targets remain `UP`.

---

## 9. Troubleshooting (Quick)

- **No data for a node in Grafana (later) or in queries**
  - Check Prometheus UI → **Targets**:
    - Is the job for that node `DOWN`?
  - Test directly:

    ```bash
    curl http://<ip-of-node>:9100/metrics
    ```

    If this fails, fix connectivity or node_exporter on that host.

  - Confirm the IP/port in `prometheus.yml` are correct.

- **prometheus.example.lan does not work**
  - Check DNS (`nslookup prometheus.example.lan`).
  - Check Traefik dashboard to see if the `prometheus` router is healthy.
  - Check logs:

    ```bash
    cd ~/docker/monitoring
    docker compose logs prometheus
    # also:
    docker compose logs traefik   # if Traefik is in another stack, check its logs there
    ```

With this runbook, you have a clean, reproducible setup for Prometheus on `docker01`, ready to be consumed by Grafana or other tools in your monitoring stack.