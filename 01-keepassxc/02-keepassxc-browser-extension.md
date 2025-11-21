# KeePassXC Browser Extension – Runbook

This runbook describes how to set up the KeePassXC browser extension (KeePassXC-Browser) so your browser can autofill usernames and passwords from your KeePassXC database.

Applies to: Windows with KeePassXC installed, using Chrome / Edge / Firefox.

---

## 0. Prerequisites

- KeePassXC is already installed and working.
- You have a KeePassXC database (`.kdbx`) with at least one entry.
- Supported browser:
  - Google Chrome or Chromium-based (e.g. Microsoft Edge, Brave), or
  - Mozilla Firefox.
- You have admin or install rights in the browser (can install extensions).

---

## 1. Enable Browser Integration in KeePassXC

1. Open **KeePassXC** on your PC.
2. Unlock your database.
3. Go to **Tools → Settings** (or **Database → Database Settings**, depending on version).
4. In the left sidebar, select **Browser Integration**.
5. Check **Enable KeePassXC Browser Integration**.
6. Under **Supported browsers**, tick the browsers you plan to use:
   - **Chrome / Chromium**
   - **Firefox**
   - Others if needed.
7. Click **OK** or **Apply** to save the settings.

KeePassXC is now ready to talk to the browser extension.

---

## 2. Install the Browser Extension

### 2.1. Google Chrome / Microsoft Edge (Chromium)

1. Open your browser (Chrome or Edge).
2. Go to the **Chrome Web Store**.
3. Search for: `KeePassXC-Browser`.
4. Make sure the publisher is **KeePassXC Team**.
5. Click **Add to Chrome** (or **Get** / **Add extension** in Edge).
6. Confirm installation.

### 2.2. Mozilla Firefox

1. Open **Firefox**.
2. Go to **Add-ons** (about:addons) or open the Firefox Add-ons website.
3. Search for: `KeePassXC-Browser`.
4. Make sure the publisher is **KeePassXC Team**.
5. Click **Add to Firefox** and confirm.

After installation, you should see the KeePassXC icon in your browser toolbar.

---

## 3. Connect Browser Extension to KeePassXC

You only need to pair the browser with KeePassXC once for each browser profile.

1. Make sure **KeePassXC is running** and your database is **unlocked**.
2. Click the **KeePassXC-Browser icon** in the browser toolbar.
3. You will see a message that the extension is not yet connected.
4. Click **Connect** (or similar button).
5. KeePassXC will show a prompt asking to allow a new browser connection:
   - It will show a random key name or connection ID.
6. Confirm the connection in KeePassXC.
7. Optionally give the connection a friendly name (e.g. `Chrome-main` or `Firefox-home`).

Once paired, the browser extension and KeePassXC can communicate.

---

## 4. Test Autofill on a Login Page

Example: a local service like `https://pve01.example.lan:8006` (replace with your own URL).

1. Open a login page in your browser where you have a stored entry in KeePassXC:
   - Make sure the **URL field** in the KeePassXC entry matches (or contains) the login URL.
2. Click inside the username or password field (or click the KeePassXC icon in the field / toolbar).
3. The KeePassXC-Browser extension will:
   - Show matching entries for that site, or
   - Prompt KeePassXC to search your database.
4. Choose the correct entry.
5. The extension should autofill username and password.

If no entries are shown, check:

- The **URL** in the KeePassXC entry (must match the domain / path enough to be recognized).
- That the KeePassXC database is unlocked.
- That the browser is correctly connected in **Settings → Browser Integration**.

---

## 5. Control and Security Settings

In KeePassXC, under **Tools → Settings → Browser Integration**, you can adjust:

- **General**
  - Allow or disallow connection from new/untrusted browsers.
  - Require **user confirmation** each time a site asks for credentials.
- **Site-specific control**
  - Optionally limit which URLs are allowed to query the database.
- **Timeouts**
  - You can rely on KeePassXC auto-lock (from **Settings → Security**) so that browser integration stops working when the database is locked.

Recommended for homelab:

- Enable browser integration only on your main machine.
- Require at least a confirmation prompt before autofill on new sites.
- Let KeePassXC auto-lock after a short period of inactivity.

---

## 6. Updating or Removing the Extension

### Update

- Browser extensions usually update automatically via the browser’s update mechanism.
- If you suspect an issue:
  - Check the extension version in the browser’s extensions/add-ons page.
  - Optionally reinstall it from the official store.

### Remove

1. Open your browser’s **Extensions / Add-ons** page.
2. Find **KeePassXC-Browser**.
3. Choose **Remove** or **Uninstall**.
4. Optionally, in KeePassXC:
   - Go to **Tools → Settings → Browser Integration**.
   - Remove unused / stale browser connections.

---

## 7. Related Runbooks

- `installer-keepassxc.md` – Install KeePassXC and create the first database
- `proxmox-users-admin-2fa.md` – Proxmox admin accounts (good candidates to store in KeePassXC)
- `proxmox-acme-loopia.md` – ACME / Let’s Encrypt (API credentials can be stored in KeePassXC)