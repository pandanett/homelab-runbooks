# KeePassXC – Install and First Setup – Runbook

This runbook describes how to install KeePassXC as a password vault on Windows and do a minimal first-time setup.

Intended use:
- Store passwords for homelab (Proxmox, DNS, VPN, API keys, etc.)
- General password vault for other services

---

## 0. Prerequisites

- Windows 10 or 11.
- Local admin rights on the machine.
- A folder where you will store the KeePass database file, for example:
  - `C:\Users\<user>\Documents\KeePass\`
  - or a synced folder (OneDrive, Dropbox, etc.) if you want offsite backup.

---

## 1. Download KeePassXC

1. Open: https://keepassxc.org
2. Click **Download**.
3. Under **Windows**, choose:
   - **Installer (EXE)** (not the portable version) for easiest use.
4. Save the file, e.g. in your `Downloads` folder.

---

## 2. Install KeePassXC on Windows

1. Locate the installer you downloaded, e.g.:
   - `KeePassXC-<version>-Win64.exe`
2. Double-click the file.
3. If Windows asks whether to allow the app to make changes, click **Yes**.
4. In the installer:
   - License: accept.
   - Install type: **Standard** is fine.
   - Install location: leave the default unless you have a specific reason.
   - Components: default selections are OK.
5. Click **Install**.
6. When installation completes, click **Finish** and let KeePassXC start.

---

## 3. First Start – Create a New Database

When KeePassXC starts the first time:

1. Choose **Create new database**.
2. Database name, e.g.:
   - `Homelab Passwords` or `Infra Passwords`.
3. Description (optional), e.g.:
   - `Passwords for homelab, network and related services`.
4. Click **Continue**.

### 3.1. Encryption Settings

1. KeePassXC will propose strong defaults (e.g. AES-256).
2. Leave the defaults as they are.
3. Click **Continue**.

### 3.2. Master Password

This is the **only** password you must never forget.

1. Enter a strong master password:
   - Long (16+ characters).
   - Something you can remember but that is hard to guess.
2. Confirm the same password in the second field.
3. Do **not** store this password in plain text anywhere.
4. Click **Done**.

KeePassXC will now ask where to save the database file (`.kdbx`).

### 3.3. Save the Database File

1. Choose a folder, for example:
   - `C:\Users\<user>\Documents\KeePass\`
2. File name, e.g.:
   - `homelab.kdbx`
3. Click **Save**.

The database is now created and unlocked.