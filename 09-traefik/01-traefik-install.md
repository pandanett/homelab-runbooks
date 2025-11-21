# Traefik – Install on docker01 (HTTP-only) – Runbook

This runbook describes how to set up Traefik as a reverse proxy on a Docker host `docker01`, so services in Docker can be reached on their own subdomains, for example:

- `whoami.example.lan` (test app)
- `grafana.example.lan`
- `gitea.example.lan`
- `netbox.example.lan`
- etc.

This version runs **HTTP only (port 80)** inside LAN / VPN.  
HTTPS / Let’s Encrypt is handled in a separate runbook.

Example host: `docker01.example.lan`  
Example IP: `192.168.50.30`

> Replace hostnames and IP addresses with values that match your own environment.

---

## 0. Prerequisites

- Proxmox host: e.g. `pve01`
- A dedicated Docker VM: `docker01` (Ubuntu Server 22.04/24.04)
- On `docker01`:
  - Hostname: `docker01`
  - IP: `192.168.50.30/24` (example)
  - User: regular sudo user (e.g. `admin`) with SSH key login
  - Docker and `docker compose` installed  
    → see `installer-docker.md`
  - Suggested directory structure:
    - `~/docker/traefik`
    - `~/docker/apps`
- DNS:
  - A local DNS server (e.g. AdGuard Home on `adguard01` at `192.168.50.10`)
  - Ability to add local DNS overrides for `*.example.lan`

Goals in this runbook:

1. Create a dedicated Docker network `traefik`
2. Run Traefik in Docker on `docker01`
3. Expose:
   - HTTP on port 80
   - Traefik dashboard on port 8080 (internal, insecure)
4. Put a simple test app (`whoami`) behind Traefik on `whoami.example.lan`
5. Provide a template for putting new services behind Traefik.

---

## 1. Create Docker Network `traefik`

SSH to `docker01` as your user (e.g. `admin`).

Create the network:

```bash
docker network create traefik
```

Verify:

```bash
docker network ls | grep traefik
```

You should see something like:

```text
traefik   bridge   ...
```

This network will be used by both Traefik and any apps that should be published through Traefik.

---

## 2. Directories for Traefik and Apps

Create standard directories (if they don’t already exist):

```bash
mkdir -p ~/docker/traefik
mkdir -p ~/docker/apps
```

---

## 3. Traefik – docker-compose.yml

Switch to the Traefik directory:

```bash
cd ~/docker/traefik
```

Create `docker-compose.yml`:

```bash
nano docker-compose.yml
```

Content:

```yaml
services:
  traefik:
    image: traefik:v3.1
    container_name: traefik
    command:
      - "--api.dashboard=true"
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.http.address=:80"
    ports:
      - "80:80"      # HTTP to Traefik
      - "8080:8080"  # Traefik dashboard
    networks:
      - traefik
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
    restart: unless-stopped

networks:
  traefik:
    external: true
```

Key settings:

- `--providers.docker=true`  
  Traefik reads configuration (routers/services) from Docker labels.
- `--providers.docker.exposedbydefault=false`  
  No containers are exposed automatically; they must opt in via `traefik.enable=true`.
- `--entrypoints.http.address=:80`  
  Defines an HTTP entrypoint on port 80.
- `ports`  
  - `80:80` → reverse proxy entrypoint for services
  - `8080:8080` → Traefik dashboard (insecure, internal use only)
- Docker socket is mounted read-only so Traefik can discover containers.

---

## 4. Start Traefik

From `~/docker/traefik`:

```bash
docker compose up -d
```

Check that the container is running:

```bash
docker ps
```

You should see:

- `traefik:v3.1`
- Ports: `0.0.0.0:80->80/tcp, 0.0.0.0:8080->8080/tcp`

---

## 5. Verify the Traefik Dashboard

From a machine on the LAN:

1. Open a browser and visit:

   ```text
   http://192.168.50.30:8080
   ```

   or, if you already have local DNS:

   ```text
   http://docker01.example.lan:8080
   ```

2. You should see the Traefik dashboard.

At this point there are no routers/services yet – just the dashboard.

---

## 6. Example: Test App whoami Behind Traefik

This step is just to verify the full chain (Traefik + labels + network + DNS).  
You can remove the app afterwards.

### 6.1 Create Directory for whoami

```bash
mkdir -p ~/docker/apps/whoami
cd ~/docker/apps/whoami
```

### 6.2 docker-compose.yml for whoami

```bash
nano docker-compose.yml
```

Content:

```yaml
services:
  whoami:
    image: traefik/whoami
    container_name: whoami
    networks:
      - traefik
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`whoami.example.lan`)"
      - "traefik.http.routers.whoami.entrypoints=http"
      - "traefik.http.services.whoami.loadbalancer.server.port=80"

networks:
  traefik:
    external: true
```

Label explanation:

- `traefik.enable=true`  
  Tells Traefik to include this container.
- `traefik.http.routers.whoami.rule=Host(\`whoami.example.lan\`)`  
  Requests with Host `whoami.example.lan` are routed here.
- `traefik.http.routers.whoami.entrypoints=http`  
  Uses the HTTP entrypoint (port 80).
- `loadbalancer.server.port=80`  
  Internal port in the whoami container that Traefik sends traffic to.

### 6.3 Start whoami

```bash
cd ~/docker/apps/whoami
docker compose up -d
docker ps
```

You should now see both `traefik` and `whoami` among the running containers.

---

## 7. Test Traefik Routing Without DNS (From docker01)

On `docker01`:

```bash
curl -H "Host: whoami.example.lan" http://localhost
```

Expected output:

- A small info response that includes:
  - `Hostname: <something>`
  - `Host: whoami.example.lan`
  - Various `X-Forwarded-*` headers

This confirms:

- Traefik listens on port 80
- The router rule matches `whoami.example.lan`
- Traffic is being forwarded to the `whoami` container via the `traefik` network.

---

## 8. Local DNS for whoami.example.lan

Goal: clients in LAN / VPN reach the app via `http://whoami.example.lan`.

### 8.1 Add DNS Override in Your DNS Server

Example with AdGuard Home:

1. Open AdGuard Home UI:

   ```text
   http://adguard01.example.lan
   ```
   or
   ```text
   http://192.168.50.10
   ```

2. Log in.
3. Go to the menu for **DNS rewrites / Custom DNS records**.
4. Add a new record:
   - Domain: `whoami.example.lan`
   - IP address: `192.168.50.30` (IP of `docker01`)
5. Save.

Now all clients that use this DNS server resolve:

```text
whoami.example.lan → 192.168.50.30
```

instead of any public DNS record.

### 8.2 Test from a Client

On a Windows client (PowerShell):

```powershell
nslookup whoami.example.lan
```

Expected:

```text
Address: 192.168.50.30
```

If not, clear DNS cache and try again:

```powershell
ipconfig /flushdns
nslookup whoami.example.lan
```

### 8.3 Test in a Browser

Open:

```text
http://whoami.example.lan
```

You should see the same info response that `curl` displayed.

Now the chain DNS → Traefik → whoami is working.

---

## 9. Remove the Test App (Optional)

When you’re done testing, you can stop and remove `whoami`:

```bash
cd ~/docker/apps/whoami
docker compose down
```

Traefik stays running and is ready for real applications.

---

Further extensions (separate runbooks):

- Traefik with HTTPS and Let’s Encrypt (ACME)
- Putting Grafana, NetBox, Gitea, etc. behind Traefik