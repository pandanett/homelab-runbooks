# Proxmox – ACME / Let's Encrypt with Loopia DNS – Runbook

This runbook describes how to issue and automatically renew HTTPS certificates for Proxmox VE using ACME (Let's Encrypt) with the **Loopia DNS** plugin (DNS-01 challenge).

Applies to: any Proxmox VE node or cluster (e.g. `pve01.example.com`).

> Replace `example.com` and hostnames with your own domain.

---

## 0. Prerequisites

- Proxmox VE installed and accessible via web GUI.
- A domain you control, managed by **Loopia** DNS (e.g. `example.com`).
- A DNS record for your Proxmox node, e.g.:
  - `pve01.example.com` → your public IP (or just existing DNS zone in Loopia; DNS‑01 does not require specific A record).
- A Loopia API user with rights to manage DNS records (see separate runbook for details).

Keep ready:

- **Loopia API username**, e.g. `dnsuser@exampleapi`
- **Loopia API password** (stored in a password manager)

---

## 1. Create / Verify Loopia API User (Summary)

> If you already have an API user for ACME, you can skip this section.

1. Log in to the **Loopia** control panel.
2. Go to the **API / Technical** section.
3. Create a dedicated API user, e.g. `dnsapi@exampleapi`.
4. Give it permissions for:
   - `addZoneRecord`
   - `removeZoneRecord`
   - `getZoneRecords`
   - `addSubdomain`
   - `removeSubdomain`
   - `getSubdomains`
   - `getDomains`
5. Store the username and password in your password manager.

---

## 2. Create an ACME Account in Proxmox

1. Log in to the Proxmox web GUI as an admin user.
2. Click **Datacenter** in the left tree.
3. Go to **ACME → Accounts**.
4. Click **Add**.
5. Fill in:
   - **Name:** e.g. `le-homelab`
   - **Directory URL:**
     - For production (recommended after testing):  
       `https://acme-v02.api.letsencrypt.org/directory`
     - For testing only (staging):  
       `https://acme-staging-v02.api.letsencrypt.org/directory`
   - **E-Mail:** a real address you read (Let’s Encrypt expiry notices).
6. Click **Register** (or **Create** then **Register**) and confirm.

You should now see the ACME account listed with status `valid`.

---

## 3. Configure Loopia Challenge Plugin in Proxmox

1. Still under **Datacenter**, go to **ACME → Challenge Plugins**.
2. Click **Add**.
3. Set:
   - **ID / Name:** e.g. `loopia`
   - **Plugin:** select `loopia` from the dropdown.
4. In the plugin parameters / fields (exact UI may vary by version), fill in:
   - **LOOPIA_API_USER:** your Loopia API username  
     (e.g. `dnsapi@exampleapi`)
   - **LOOPIA_API_PASSWORD:** your Loopia API password
5. Save the plugin.

You should now see something like:

- Plugin: `loopia`
- API: `loopia`

in the **Challenge Plugins** list.

---

## 4. Request a Certificate for a Proxmox Node

Example: node `pve01` with FQDN `pve01.example.com`.

1. In the left tree, click on the **node** (e.g. `pve01`).
2. Go to **System → Certificates → ACME** (or **Certificates** tab, then ACME section).
3. Click **Add** or **Order Certificates** (wording may vary).
4. Fill in:
   - **Domain:** `pve01.example.com`
   - **ACME Account:** `le-homelab` (or the name you used in section 2)
   - **Challenge Plugin:** `loopia`
5. Confirm / start the order.

Proxmox will now:

- Use the Loopia plugin to create `_acme-challenge` TXT records in your Loopia DNS zone.
- Wait for DNS propagation.
- Complete the DNS-01 challenge with Let’s Encrypt.
- Fetch and install the certificate for `pve01.example.com`.

You can view logs in the ACME task window to confirm success.

When successful, the **Certificates** tab for the node should show a valid Let’s Encrypt certificate for your hostname.

---

## 5. Make Proxmox GUI Use the New Certificate

Normally, when the ACME task completes successfully, Proxmox automatically:

- Stores the certificate and key under `/etc/pve/local/pve-ssl.pem` and `pve-ssl.key`
- Restarts the API/web services (or prompts you to do so)

Check:

1. Node → **System → Certificates**.
2. Verify that:
   - The certificate **Issuer** is *Let’s Encrypt*.
   - The **Common Name (CN)** / SAN includes `pve01.example.com`.
3. Open the Proxmox GUI in your browser using the FQDN:

   `https://pve01.example.com:8006`

The browser should now show a valid HTTPS padlock (no self-signed warning).

---

## 6. Renewal

- Proxmox sets up automatic renewal using its internal ACME tooling.
- Certificates are typically renewed ~30 days before expiry.

To **force** a renewal manually for testing:

1. Go to the node → **System → Certificates → ACME**.
2. Use the **Order Certificates** / **Run** button again (depending on UI).
3. Watch the log; it should complete without errors.

If DNS/Loopia credentials are still valid, renewal should be automatic and unattended.

---

## 7. Troubleshooting

Common issues:

- **Incorrect Loopia credentials**
  - ACME task log will show authentication errors.
  - Re-check username/password in the Challenge Plugin config.
- **Wrong domain / zone**
  - Make sure `example.com` is the domain in Loopia that matches your hostnames.
- **DNS propagation delays**
  - DNS-01 depends on TXT records being visible. If validation fails intermittently, try again later or use the staging directory while testing.
- **Clock skew**
  - Ensure the Proxmox node has correct time (NTP enabled under **Datacenter → Cluster → Time**).

---

## 8. Related Runbooks

- `loopia-dns.md` – Loopia DNS and API user setup
- `proxmox-install.md` – Install Proxmox VE
- `proxmox-non-subscription-repo.md` – Switch to no-subscription APT repo
- `proxmox-users-admin-2fa.md` – Users, admin account and 2FA in Proxmox
- `traefik-https-letsencrypt.md` – Using Let’s Encrypt with Loopia DNS from Traefik (if applicable)
