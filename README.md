# How-to-Install-Nameecheap

Absolutely — the full guide I created **is already in Markdown format**.  
But if you want it even cleaner, here is the **final polished Markdown version**, ready to paste into GitHub, Notion, Obsidian, or any `.md` file.

---

# 🛡️ Complete How‑To Guide: Issuing & Installing a Namecheap PositiveSSL Multi‑Domain Certificate (DNS Validation)

This guide explains how to activate, validate, issue, and install a **PositiveSSL Multi‑Domain** certificate from Namecheap using **DNS (CNAME) validation**.

Your SSL covers:

- **www.tijha.com**  
- **www.benealpha.com**  
- **www.atarifix.com**

Status: **Pending — Not Issued**  
Validation method: **DNS (CNAME)**  
SANs used: **3 of 3**

---

## 📌 Overview

1. Reissue or activate the SSL  
2. Retrieve DNS CNAME validation records  
3. Add CNAMEs to your DNS provider  
4. Verify DNS propagation  
5. Wait for Sectigo to issue the SSL  
6. Install the SSL in cPanel  

---

## ✅ 1. Reissue or Activate the SSL

1. Log in to Namecheap  
2. Go to **Products → SSL Certificates**  
3. Select your **PositiveSSL Multi‑Domain** certificate  
4. Click **Reissue** (or **Activate**)  
5. Paste your CSR (see section 6)  
6. Add all domains you want secured:

```
www.tijha.com
www.benealpha.com
www.atarifix.com
```

> Multi‑domain SSLs **do not automatically include www** — each hostname must be added manually.

---

## ✅ 2. Choose Validation Method: DNS (CNAME)

Your Namecheap tab shows:

- Namecheap DNS → add via **Advanced DNS**  
- Namecheap Hosting DNS → add via **cPanel Zone Editor**  
- Other DNS → add via your provider  

DNS validation is the **recommended** method.

---

## ✅ 3. Retrieve Your CNAME Records

1. Click **Edit methods**  
2. Select **DNS validation**  
3. Click **Get a CNAME record**

You will receive **one CNAME per domain**, each containing:

- **Host / Name**  
- **Target / Value**  
- **Type: CNAME**

Example format:

```
Host:   _hash123.www.tijha.com
Value:  hash456.sectigo.com
Type:   CNAME
TTL:    Automatic
```

Repeat for all three domains.

---

## ✅ 4. Add the CNAME Records to DNS

### **If using Namecheap Default DNS / FreeDNS**
Go to:

**Domain List → Manage → Advanced DNS → Add New Record**

Add each CNAME exactly as provided.

---

### **If using Namecheap Hosting DNS**
Go to:

**cPanel → Zone Editor → Manage → Add Record**

Add each CNAME exactly as provided.

---

### **If using another DNS provider**
Add the CNAMEs in that provider’s DNS panel.

---

### ⚠️ Important Rules

- Do **not** modify the host value  
- Do **not** add quotes or spaces  
- Do **not** proxy the record (Cloudflare → set to **DNS Only**)  
- Do **not** replace the CNAME with an A record  

---

## ✅ 5. Verify DNS Propagation

Use MXToolbox:

**https://mxtoolbox.com/CnameLookup.aspx**

Steps:

1. Paste the **Host/Name** value  
2. Click **CNAME Lookup**  
3. Look for:

```
DNS record published
```

If not found, wait 5–30 minutes.

---

## ✅ 6. Generate a CSR in cPanel

1. Log in to **cPanel**  
2. Go to **Security → SSL/TLS**  
3. Click **Generate, view, or delete Certificate Signing Requests (CSR)**  
4. Fill in your details  
5. Enter your primary domain (e.g., tijha.com)  
6. Generate CSR  
7. Copy the full block:

```
-----BEGIN CERTIFICATE REQUEST-----
...
-----END CERTIFICATE REQUEST-----
```

Paste this into Namecheap during reissue.

---

## ✅ 7. Wait for SSL Issuance

Once DNS validation succeeds:

- Sectigo issues the certificate  
- Namecheap updates status to **Issued**  
- Files are emailed to the SSL recipient (**natejboyo**)  

---

## ✅ 8. Install the SSL in cPanel

1. Go to **cPanel → SSL/TLS → Manage SSL Sites**  
2. Select each domain  
3. Paste:

- **Certificate (CRT)**  
- **Private Key**  
- **CA Bundle**

4. Click **Install Certificate**

This replaces any previous certificate automatically.

---

## 📌 Troubleshooting

### DNS validation fails
- Ensure the CNAME host is exact  
- Remove conflicting A/AAAA records  
- Disable Cloudflare proxy (grey cloud)  
- Wait for propagation  

### www still shows “Not Secure”
- Confirm **www.domain.com** is included as a SAN  
- Confirm SSL is installed for both root + www  
- Check redirects  

---

## 🎯 Final Result

Once complete:

- **www.tijha.com → Secure**  
- **www.benealpha.com → Secure**  
- **www.atarifix.com → Secure**

Your multi‑domain SSL will be fully validated, issued, and installed.

