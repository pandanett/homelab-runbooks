# AdGuard Home – Install on Proxmox LXC (adguard01) – Runbook

This runbook describes how to set up AdGuard Home as a local DNS server and ad/tracking filter in an LXC container on a Proxmox VE host.

Intended host: `adguard01.example.lan`  
Example IP: `192.168.1.135`

> Replace hostnames and IP addresses with values that match your own network.

---

## 0. Prerequisites

- Proxmox VE is running and you can access the web GUI.
- You have a working LAN behind your main router/gateway.
- You have a free IP address for `adguard01`, e.g. `192.168.1.135`.
- You can log in to Proxmox as an admin user (e.g. `admin@pve` or `root@pam`).
- You have a Debian LXC template available (e.g. Debian 12 standard).

---

## 1. Create LXC Container for AdGuard Home

In the Proxmox web GUI:

1. Select the node (e.g. `pve01`) in the left tree.
2. Click **Create CT**.
3. **General** tab:
   - **CT ID:** choose a free ID, e.g. `201`
   - **Hostname:** `adguard01`
   - **Password:** set a strong root password (used to log into the container).
   - Check **Unprivileged container** (recommended).
4. **Template** tab:
   - **Storage:** `local` (or wherever your CT templates are stored).
   - **Template:** choose a Debian 12 standard template, e.g. `debian-12-standard_12.x-1_amd64.tar.zst`.
5. **Disks** tab:
   - **Disk size:** `4`–`8` GiB is enough for AdGuard Home.
6. **CPU** tab:
   - **Cores:** `1` (you can increase later if needed).
7. **Memory** tab:
   - **Memory (MiB):** `512` (or `1024` if you want more headroom).
   - **Swap (MiB):** `512`.
8. **Network** tab:
   - **Bridge:** `vmbr0` (or your main LAN bridge).
   - **IPv4:** `DHCP` (we’ll assign a static lease on the router later).
9. **DNS** tab:
   - Leave defaults (use host settings).
10. Tick **Start after created**.
11. Click **Finish**.

The container `adguard01` is now created and started.

---

## 2. Find IP Address and Create DHCP Reservation

1. In Proxmox GUI:
   - Select `adguard01` → **Console**.
   - Log in as `root` with the password you set.
2. Run:

   ```bash
   ip a
   ```

3. Note the IPv4 address on interface `eth0`, e.g. `192.168.1.135/24`.

4. On your router/gateway (e.g. UniFi / other):
   - Open the DHCP / clients section.
   - Find the client corresponding to `adguard01` (by hostname or MAC address).
   - Create a **static DHCP reservation** so `adguard01` always gets the same IP, e.g. `192.168.1.135`.

---

## 3. Install AdGuard Home in the Container

In Proxmox GUI → `adguard01` → **Console** (or SSH directly to its IP):

1. Update packages:

   ```bash
   apt update
   apt upgrade -y
   ```

2. Install basic tools:

   ```bash
   apt install -y curl tar
   ```

3. Create a directory for AdGuard Home and go there:

   ```bash
   cd /opt
   ```

4. Download the latest AdGuard Home for Linux (amd64):

   ```bash
   curl -L https://static.adguard.com/adguardhome/release/AdGuardHome_linux_amd64.tar.gz -o AdGuardHome.tar.gz
   ```

   > If this URL changes, check the official documentation for the latest download link.

5. Extract it:

   ```bash
   tar -xzf AdGuardHome.tar.gz
   ```

   This creates `/opt/AdGuardHome`.

6. Enter the AdGuard Home directory:

   ```bash
   cd /opt/AdGuardHome
   ```

7. Install AdGuard Home as a system service:

   ```bash
   ./AdGuardHome -s install
   ```

8. Start the service (if not already running):

   ```bash
   systemctl start AdGuardHome
   ```

9. Verify status:

   ```bash
   systemctl status AdGuardHome
   ```

   You should see `active (running)` and a line showing the web UI address, usually `http://<IP>:3000`.

---

## 4. First-Time Web Setup

From a PC on the same network:

1. Open a browser and go to:

   ```text
   http://<adguard01-IP>:3000
   ```

   For example: `http://192.168.1.135:3000`.

2. Follow the setup wizard:

   - **Admin interface:**
     - Listen on: all interfaces
     - Port: `80`
       - This lets you later use `http://adguard01.example.lan/` without a port number.

   - **DNS server:**
     - Listen on: all interfaces
     - Port: `53` (default DNS)

3. Choose an **admin username** and **password** for the AdGuard web UI.  
   - Store this in your password manager / KeePassXC.

4. Upstream DNS servers: choose a secure option, for example:

   - `https://dns10.quad9.net/dns-query` (DNS over HTTPS)

   You can adjust this later under **Settings → DNS**.

5. Finish the wizard.

Afterwards, AdGuard Home is available at:

- Web UI: `http://<adguard01-IP>/` (port 80)
- DNS server: `<adguard01-IP>` on port 53

---

## 5. Use AdGuard Home as Primary DNS for the Network

### 5.1. Configure the Router to Use AdGuard

On your router / gateway:

1. Log in to its admin interface.
2. Find the LAN / DHCP configuration.
3. Under DNS settings, set:

   - **Primary DNS server:** IP of `adguard01` (e.g. `192.168.1.135`)
   - **Secondary DNS server:**
     - Leave empty to force all DNS through AdGuard, **or**
     - Set an external resolver (e.g. `1.1.1.1`) if you want a fallback when AdGuard is down.

4. Save/apply the settings.

New DHCP clients will now get AdGuard as their DNS server. Existing clients may need to:

- Renew their DHCP lease (disable/enable interface, or `ipconfig /renew` on Windows), or
- Wait until next DHCP renewal.

### 5.2. Verify That DNS Goes Through AdGuard

1. On a client (PC/phone), browse to a website (e.g. `www.google.com`).
2. In the AdGuard UI:
   - Go to **Dashboard** or **Query Log**.
   - You should see DNS requests from client IPs passing through AdGuard.

---

## 6. Enable Blocklists and Basic Filtering

1. In the AdGuard web UI, go to **Filters → DNS blocklists** (or similar).
2. Ensure at least one reasonable blocklist is enabled, such as:
   - *AdGuard DNS filter* (default)
3. Add more lists carefully if needed. Too many or aggressive lists can break some websites.
4. Under **Settings → General**, adjust protection level and logging as desired.

---

## 7. Local DNS Records (Internal Names)

To access internal services by name instead of IP:

1. In the AdGuard UI, go to **Settings → DNS → DNS rewrites** (or similar section).
2. Add entries like:

   - Domain: `adguard01.example.lan` → Reply: `192.168.1.135`
   - Domain: `pve01.example.lan` → Reply: `192.168.1.2`
   - Domain: `docker01.example.lan` → Reply: `192.168.1.30`

3. Save changes.
4. Test from a client:

   ```bash
   ping adguard01.example.lan
   ping pve01.example.lan
   ```

   They should resolve to the correct internal IPs.

---

## 8. Operations and Maintenance

### 8.1. Useful systemctl Commands (inside the container)

- Check status:

  ```bash
  systemctl status AdGuardHome
  ```

- Restart service:

  ```bash
  systemctl restart AdGuardHome
  ```

- Stop service:

  ```bash
  systemctl stop AdGuardHome
  ```

### 8.2. Update AdGuard Home

1. Log in to the container console or via SSH.
2. Go to the AdGuard directory:

   ```bash
   cd /opt/AdGuardHome
   ```

3. Stop the service:

   ```bash
   systemctl stop AdGuardHome
   ```

4. Download the latest release and extract (same method as install, overwriting binaries):
   - Check official docs for the current download URL.
5. Start the service again:

   ```bash
   systemctl start AdGuardHome
   ```

6. Verify:
   - Web UI is reachable.
   - DNS queries still flow through AdGuard.