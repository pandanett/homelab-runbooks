
# Move a Server Between VLANs – Runbook

This runbook describes a repeatable way to move a Linux server from one VLAN/subnet to another in a homelab.

In the example below we move a VM called **server01**:

- From **LAN**: `192.168.1.0/24`, gateway `192.168.1.1`
- To **Servers**: `192.168.20.0/24`, gateway `192.168.20.1`
- DNS server: `192.168.1.135` (AdGuard)
- Domain: `homelab.lan`
- Hostname: `server01.homelab.lan`

The same pattern can be used for any other server and VLAN pair in the lab.

---

## 0. Prerequisites

You have:

- A working router / firewall that handles multiple VLANs (UniFi gateway or similar)
- An existing VLAN/subnet for clients, e.g. **LAN**: `192.168.1.0/24`
- A separate VLAN/subnet for servers, e.g. **Servers**: `192.168.20.0/24`
- A Linux server (Ubuntu / Debian) that uses **netplan** for network configuration
- SSH access to the server, or console access via the hypervisor (Proxmox, ESXi, etc.)
- Access to internal DNS (AdGuard Home or similar) and any services that talk to the server (Traefik, Prometheus, NetBox, etc.)

---

## 1. Map the current and target networks

1. On the router / gateway:
   - Confirm that the **LAN** subnet exists:
     - Subnet: `192.168.1.0/24`
     - Gateway: `192.168.1.1`
   - Confirm that the **Servers** subnet exists:
     - Subnet: `192.168.20.0/24`
     - Gateway: `192.168.20.1`
2. In DNS (AdGuard / other):
   - Find the A record or local override for `server01.homelab.lan`.
   - Note the IP it currently points to (for example `192.168.1.50`).
3. On the hypervisor:
   - Verify that **server01** is attached to a virtual NIC / bridge that has connectivity to the router (and thus the Servers VLAN).
   - In many homelab setups the hypervisor bridge sits on a trunk / untagged port towards the gateway, so only the VM’s IP configuration needs to change.

Goal: server01 should have a static IP in the Servers subnet, for example `192.168.20.50`.

---

## 2. Check current network configuration on the server

Log in to the server (SSH or console):

```bash
ssh pandanett@server01.homelab.lan
# or ssh pandanett@192.168.1.50
```

Check interfaces and routes:

```bash
ip a
ip r
```

Typical result:

- Interface: `ens18`
- IP: `192.168.1.50/24`
- Default route via `192.168.1.1`

This confirms that server01 currently lives in the LAN subnet.

---

## 3. Backup the netplan configuration

On server01:

```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
sudo nano /etc/netplan/50-cloud-init.yaml
```

If the file has a different name (for example `01-netcfg.yaml`), use that instead – the steps are the same.

---

## 4. Set a static IP in the Servers VLAN

We change the configuration so that `ens18` gets a static IP in the Servers subnet: `192.168.20.50/24` and gateway `192.168.20.1`.

Example complete netplan file:

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 192.168.20.50/24
      routes:
        - to: default
          via: 192.168.20.1
      nameservers:
        addresses:
          - 192.168.1.135    # AdGuard
          - 1.1.1.1
        search:
          - homelab.lan
```

Key points:

- `dhcp4: no` – the server no longer uses DHCP for its IP address.
- `addresses` – new static IP in the Servers subnet.
- `routes` – default route points to the Servers gateway (`192.168.20.1`).
- `nameservers` – still points to AdGuard and an external resolver.
- `search` – the domain used for short hostnames, here `homelab.lan`.

Save the file and exit the editor.

---

## 5. Apply the new network configuration and test

On server01:

```bash
sudo netplan apply
```

If netplan complains about YAML errors, it is almost always indentation or spacing. Fix the file and run `netplan apply` again.

Check addresses and routes:

```bash
ip a
ip r
```

You should now see:

- `ens18` with `192.168.20.50/24`
- Default route via `192.168.20.1`

Test local network and internet:

```bash
ping -c3 192.168.20.1
ping -c3 8.8.8.8
```

If both work, server01 now has connectivity from the new VLAN.

If you lose connectivity completely and need to roll back:

```bash
sudo mv /etc/netplan/50-cloud-init.yaml.bak /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```

---

## 6. Update DNS to the new IP

On the DNS server (AdGuard in this example):

1. Open the page for DNS rewrites / local hostnames.
2. Find the entry for:

   ```text
   server01.homelab.lan
   ```

3. Change the IP from `192.168.1.50` to:

   ```text
   192.168.20.50
   ```

4. Save.

On a client machine (Windows):

```powershell
ipconfig /flushdns
nslookup server01.homelab.lan
```

The answer should now be:

```text
Name:    server01.homelab.lan
Address: 192.168.20.50
```

---

## 7. Update services that talk to server01

When a server moves to a new subnet, other systems often point to it:

- Reverse proxy (Traefik / Nginx / HAProxy)
- Monitoring (Prometheus, Grafana dashboards)
- CMDB / IPAM (NetBox)
- Other applications with webhooks or integrations

### 7.1 Traefik / reverse proxy

On the Docker host where Traefik runs:

```bash
cd /home/pandanett/docker
grep -R "192.168.1.50" -n .
```

If the Traefik configuration uses IP addresses, replace them with the hostname – for example:

```yaml
# Before
- url: "http://192.168.1.50:8000"

# After
- url: "http://server01.homelab.lan:8000"
```

Restart the stack that includes Traefik:

```bash
docker compose up -d
```

Goal: Traefik should use DNS names (`server01.homelab.lan`) instead of hard‑coded IPs.

### 7.2 Prometheus

On the Prometheus server:

- Open `prometheus.yml` (or equivalent).
- Find the job for server01, for example:

  ```yaml
  - job_name: "server01"
    static_configs:
      - targets:
          - "server01.homelab.lan:9100"
  ```

If it previously used `192.168.1.50:9100`, change it to the hostname so that future IP/VLAN moves don’t break scraping.

Restart the Prometheus container.

### 7.3 NetBox / IPAM

In NetBox:

1. Find the device or VM `server01`.
2. Update the primary IP address to `192.168.20.50`.
3. Attach the interface to the Servers prefix (`192.168.20.0/24`).
4. Make sure the role / tags reflect that it now lives in the Servers VLAN.

---

## 8. Final verification from a client

From a normal client (e.g. your laptop):

```powershell
ping server01.homelab.lan
ssh pandanett@server01.homelab.lan
```

Both should work without you needing to care about the underlying IP.

If server01 has a web UI or API behind Traefik, also test:

- `https://server01.homelab.lan` (direct, if applicable)
- `https://app-name.homelab.lan` (via Traefik, for example `https://netbox.homelab.lan`)

When everything works from the new VLAN, the migration is complete:

- The server has a new IP in the Servers subnet.
- DNS points to the correct address.
- Reverse proxy and monitoring talk via hostname instead of the old IP.
- CMDB / IPAM is updated.
