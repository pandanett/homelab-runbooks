# Traefik – Add New Service Behind HTTPS (ACME DNS-01) – Runbook

This runbook describes how to put a new service behind Traefik **with HTTPS** using Let’s Encrypt via **DNS-01** (for example with a DNS provider like Loopia).

Goal: add a new service behind Traefik with a valid HTTPS certificate, for example `app.example.lan`.

> Adjust domain names, IPs, and hostnames to match your own environment.

---

## 0. Prerequisites

You already have:

- A Docker host, e.g. `docker01.example.lan` with IP `192.168.50.30`
- Traefik running in Docker on that host, with:
  - HTTP entrypoint on port 80 (optionally redirecting to HTTPS)
  - HTTPS entrypoint on port 443
  - ACME configured with a DNS-01 resolver named `le-dns`
  - File provider enabled (e.g. a `./dynamic` directory mounted into Traefik)
  - DNS provider credentials available to Traefik via environment / secret file (e.g. Loopia API)
- Internal DNS (e.g. AdGuard) where you can override:
  - `*.example.lan` → `192.168.50.30` (IP of the Traefik host)

If any of this is missing, set up:

- The Traefik base stack (HTTP/HTTPS)
- ACME + DNS-01 with your DNS provider

before using this runbook.

---

## 1. Checklist Before You Start (for app.example.lan)

For a new service `app.example.lan`:

1. **Internal DNS override**
   - In your internal DNS (e.g. AdGuard), add:
     - `app.example.lan` → `192.168.50.30` (IP of `docker01` / Traefik)

2. **Service reachable over HTTP**
   - The backend service must respond on **HTTP** internally, for example:
     - `http://container-name:PORT` via a Docker network, or
     - `http://192.168.x.y:PORT` over LAN

3. **Traefik already configured for HTTPS + ACME**
   - `~/docker/traefik/docker-compose.yml` exposes ports `80` and `443`
   - Traefik static config defines:
     - `entryPoints.http` and `entryPoints.https`
     - `certificatesResolvers.le-dns` with DNS-01 settings
   - Dynamic config directory:
     - `~/docker/traefik/dynamic/`
   - DNS API secrets file is in place (e.g. `/home/<user>/secrets/dns-provider.env`)

---

## 2. Variant A – Service Runs as Docker Container on docker01 (Labels)

Use this variant when the service is a Docker container on the same host as Traefik, for example Grafana.

### 2.1 Prerequisites

- The service runs as a Docker service in a `docker-compose.yml` on `docker01`.
- The container listens on a specific internal port (for example `3000`).

### 2.2 Steps

1. **Ensure the service uses the traefik network**

At the bottom of the service’s `docker-compose.yml`, ensure you have:

```yaml
networks:
  traefik:
    external: true
```

In the service definition (example `app`):

```yaml
services:
  app:
    image: ghcr.io/example/app:latest
    container_name: app

    # ...volumes, environment, etc...

    networks:
      - traefik
```

2. **Add Traefik labels for HTTPS**

In the same service definition:

```yaml
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=traefik"

      - "traefik.http.routers.app.rule=Host(`app.example.lan`)"
      - "traefik.http.routers.app.entrypoints=https"

      - "traefik.http.routers.app.tls=true"
      - "traefik.http.routers.app.tls.certresolver=le-dns"

      - "traefik.http.services.app.loadbalancer.server.port=3000"
```

Replace:

- `app` → your service name (router/service name)
- `app.example.lan` → your desired hostname
- `3000` → internal port the container listens on

3. **Restart the stack**

From the directory containing the compose file:

```bash
docker compose down
docker compose up -d
```

4. **Test**

Open in a browser:

```text
https://app.example.lan
```

- The first request may briefly show a warning if the certificate is still being obtained.
- Reload after a few seconds; the certificate should be a valid Let’s Encrypt cert for `app.example.lan`.

---

## 3. Variant B – Service Runs on Another Host (File Provider / dynamic/*.yml)

Use this variant when the service runs on **another machine**, e.g. `netbox01` at `192.168.50.20:8000`.

### 3.1 Prerequisites

- The backend service is reachable from Traefik, for example:
  - `http://192.168.50.20:8000`

### 3.2 Steps

1. **Create or edit a file in dynamic config directory**

On `docker01`:

```bash
cd ~/docker/traefik/dynamic
nano app.yml
```

2. **Add router + service definition**

Example for `app.example.lan` with backend `192.168.50.50:8080`:

```yaml
http:
  routers:
    app:
      rule: "Host(`app.example.lan`)"
      entryPoints:
        - https
      tls:
        certResolver: le-dns
      service: app

  services:
    app:
      loadBalancer:
        servers:
          - url: "http://192.168.50.50:8080"
```

Replace:

- `app` → router/service name
- `app.example.lan` → hostname you want to use
- `http://192.168.50.50:8080` → backend URL for your service

3. **Save the file**

In nano: `Ctrl+O`, Enter, `Ctrl+X`.

Traefik’s file provider should be configured with `watch: true`, so it will reload automatically; no Traefik restart is required.

4. **Test**

Open in a browser:

```text
https://app.example.lan
```

Monitor Traefik logs while testing:

```bash
cd ~/docker/traefik
docker logs -f traefik
```

The first request for `app.example.lan` should trigger ACME certificate issuance via `le-dns`.

---

## 4. Common Issues and Quick Troubleshooting

### 4.1 Browser Shows “TRAEFIK DEFAULT CERT”

This usually means:

- The router rule did not match (wrong `Host(\`...\`)` or wrong entrypoint).
- DNS does not point to Traefik.
- TLS/ACME failed, and Traefik falls back to its internal self-signed cert.

Check:

1. **Internal DNS**
   - `app.example.lan` must resolve to the IP of the Traefik host (e.g. `192.168.50.30`).

2. **Host rule**
   - The `Host(\`app.example.lan\`)` in your router must match exactly what you type in the browser.

3. **Traefik logs**

   ```bash
   cd ~/docker/traefik
   docker logs -f traefik
   ```

   Look for lines mentioning:
   - `acme`
   - `le-dns`
   - Errors about creating DNS records or validating `app.example.lan`.

### 4.2 First Time: “This Site Is Not Secure” Warning

Common reasons:

- The first request hits while Traefik is still obtaining the Let’s Encrypt certificate.
- The browser temporarily sees the default or old certificate.

Fix:

- Wait a few seconds and refresh.
- Optionally clear site data / cache for `app.example.lan` if the browser persists with an old certificate.

---

## 5. Copy/Paste Templates

### 5.1 Docker Container on docker01 (Labels)

Service snippet:

```yaml
services:
  app:
    image: ghcr.io/example/app:latest
    container_name: app

    # volumes, environment, etc...

    networks:
      - traefik
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=traefik"

      - "traefik.http.routers.app.rule=Host(`app.example.lan`)"
      - "traefik.http.routers.app.entrypoints=https"

      - "traefik.http.routers.app.tls=true"
      - "traefik.http.routers.app.tls.certresolver=le-dns"

      - "traefik.http.services.app.loadbalancer.server.port=3000"

networks:
  traefik:
    external: true
```

Adjust:

- `app` → your service name
- `app.example.lan` → your FQDN
- `3000` → internal container port

### 5.2 Backend on Another Host (File Provider)

`~/docker/traefik/dynamic/app.yml`:

```yaml
http:
  routers:
    app:
      rule: "Host(`app.example.lan`)"
      entryPoints:
        - https
      tls:
        certResolver: le-dns
      service: app

  services:
    app:
      loadBalancer:
        servers:
          - url: "http://192.168.50.50:8080"
```

Adjust:

- `app` → router/service name
- `app.example.lan` → hostname
- `http://192.168.50.50:8080` → backend URL

---

## 6. Mental Model (Short)

Request flow:

1. Browser → `https://app.example.lan`
2. Internal DNS → `app.example.lan` → IP of Traefik host (e.g. `192.168.50.30`)
3. Traefik:
   - Matches router with `Host(\`app.example.lan\`)` on entrypoint `https`
   - Uses `tls.certResolver=le-dns` → Let’s Encrypt via DNS-01 on your DNS provider
   - Forwards HTTP request to backend (`http://container:PORT` or `http://192.168.x.y:PORT`)
4. Response → back through Traefik → encrypted HTTPS to the client

Once this pattern is in place, you can expose any backend on `*.example.lan` behind Traefik with automatic Let’s Encrypt certificates.