# Proxmox – Users, Admin and 2FA – Runbook

This runbook shows how to:
- Create an admin user instead of using `root` daily
- Give that admin full rights
- Enable 2FA (TOTP) for both `root` and the admin user

Applies to: any Proxmox VE node or cluster (e.g. `pve01.example.lan`).

---

## 0. Prerequisites

- You can log in to the Proxmox web GUI as `root@pam`.
- You have a TOTP authenticator app (Aegis, Google Authenticator, Authy, 1Password, etc.).

---

## 1. Create an Admin Group

1. Log in to the Proxmox web GUI as `root@pam`.
2. Click **Datacenter** in the left tree.
3. Go to **Permissions → Groups**.
4. Click **Create**.
5. Set:
   - **Group ID:** `admins`
   - **Comment:** `Full Proxmox administrators`
6. Click **Create**.

---

## 2. Create an Admin User

Example: `admin@pve` as your daily admin account.

1. Still under **Datacenter**, go to **Permissions → Users**.
2. Click **Add**.
3. Set:
   - **User name:** `admin`
   - **Realm:** `Proxmox VE`
   - **Password:** strong password
   - **Enabled:** checked
4. Click **Add**.
5. Select `admin@pve` in the users list.
6. Add it to the `admins` group:
   - Click **Groups** (or **Add → Group**).
   - Choose **Group:** `admins`.
   - Confirm.

---

## 3. Give Admin Group Full Rights

1. Go to **Datacenter → Permissions → Permissions**.
2. Click **Add → Group Permission**.
3. Set:
   - **Path:** `/`
   - **Group:** `admins`
   - **Role:** `Administrator`
4. Click **Add**.

Now any user in the `admins` group (e.g. `admin@pve`) has full admin rights on the cluster.

---

## 4. Test Login as Admin

1. Log out of the web GUI.
2. Log in with:
   - **User name:** `admin`
   - **Realm:** `Proxmox VE`
   - **Password:** the password you set
3. Check that you can:
   - See **Datacenter** and all nodes
   - Open **Shell** on a node
   - Open VM / LXC configuration dialogs

If this works, use `admin@pve` for daily work instead of `root@pam`.

---

## 5. Enable 2FA (TOTP) for root@pam

1. Log in as `root@pam` in the web GUI.
2. Go to **Datacenter → Permissions → Users**.
3. Select `root@pam`.
4. Click **TFA**, **Two Factor**, or **Edit TFA** (wording depends on version).
5. Choose **TOTP**.
6. Scan the QR code with your authenticator app.
7. Enter a current TOTP code to confirm.
8. Save.

Next login as `root@pam` will ask for username, password and a TOTP code.

---

## 6. Enable 2FA (TOTP) for admin@pve

1. In the same **Users** list, select `admin@pve`.
2. Click **TFA** / **Two Factor** / **Edit TFA**.
3. Choose **TOTP**.
4. Scan the QR code with your authenticator app (keep it as a separate entry from `root@pam`).
5. Enter a current TOTP code to confirm.
6. Save.

Next login as `admin@pve` will also require TOTP.

---

## 7. Usage Pattern

- Daily use: **log in as `admin@pve` with 2FA**.
- Avoid using `root@pam` except for:
  - Initial setup
  - Recovery / troubleshooting
  - When the admin account is broken

---

## 8. Related Runbooks

- `proxmox-install.md` – Install Proxmox VE
- `proxmox-non-subscription-repo.md` – Switch to no-subscription APT repo
- `proxmox-backup-jobs.md` – Configure Proxmox backups
- `proxmox-create-vm-and-lxc.md` – Create VMs and containers