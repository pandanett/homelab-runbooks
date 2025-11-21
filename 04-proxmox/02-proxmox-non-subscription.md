# Proxmox – Non-Subscription APT Repository – Runbook

This runbook describes how to switch a Proxmox VE node from the *enterprise* APT repository (subscription) to the *no-subscription* repository for homelab use.

Applies to: any Proxmox VE node (e.g. `pve01.example.lan`).

---

## 0. Prerequisites and Warnings

- You **do not** have a Proxmox subscription.
- You have access to the Proxmox web GUI as `root` (or an admin user).
- Optionally, you also have shell access (for the CLI method).
- Example Debian codename used in the CLI method: `bookworm`. Replace it with the correct codename for your Proxmox/Debian version if needed.

---

## 1. Method A – Switch to No-Subscription Repo via GUI (Recommended)

1. Log in to the Proxmox web GUI.
2. In the left tree, click on the **node** (e.g. `pve01`).
3. Go to **Updates → Repositories**.
4. In the list of repositories:
   - Find the entry for the **enterprise** repository, e.g.  
     `https://enterprise.proxmox.com/debian/pve ... pve-enterprise`
   - Select it and click **Disable**.
5. Click **Add** and choose **No-Subscription** (or similar wording, depending on version).
6. Confirm so that a `pve-no-subscription` repo is added and **enabled**.
7. Click **Refresh** (or run an update from the GUI) to verify:
   - No errors about the enterprise repository.
   - The `pve-no-subscription` repository is listed as active.

At this point, the node uses the no-subscription repository and will stop complaining about missing subscription.

---

## 2. Method B – Switch to No-Subscription Repo via CLI (Alternative)

If you prefer to do this from the shell:

### 2.1. Open a Shell on the Proxmox Node

Use either:

- Web GUI → select node → **Shell**, or
- SSH from another machine:

```bash
ssh root@<PROXMOX-IP>
# e.g. ssh root@192.168.1.2
```

### 2.2. Disable the Enterprise Repository

1. Edit the enterprise repo file:

   ```bash
   nano /etc/apt/sources.list.d/pve-enterprise.list
   ```

2. Find the line that starts with `deb` and comment it out by adding `#` in front, for example:

   ```text
   #deb https://enterprise.proxmox.com/debian/pve bookworm pve-enterprise
   ```

3. Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in `nano`).

### 2.3. Add the No-Subscription Repository

1. Open the main sources list (or another appropriate list file):

   ```bash
   nano /etc/apt/sources.list
   ```

2. Add this line (adjust `bookworm` if your Proxmox uses a different Debian codename):

   ```text
   deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
   ```

3. Save and exit.

### 2.4. Update Package Lists

1. Refresh APT:

   ```bash
   apt update
   ```

2. Confirm that:
   - You **do not** see errors or warnings about the enterprise repository.
   - The `pve-no-subscription` repository appears in the output.

3. (Optional) Upgrade packages:

   ```bash
   apt full-upgrade
   ```

---

## 3. Related Runbooks / Next Steps

- `proxmox-install.md` – Install Proxmox VE
- `proxmox-maintenance.md` – Regular updates and maintenance
- `proxmox-backup-jobs.md` – Backup configuration and jobs