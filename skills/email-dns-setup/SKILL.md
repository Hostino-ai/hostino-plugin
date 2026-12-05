---
name: email-dns-setup
description: "Set up or fix DNS on Hostino: email records for Google Workspace, Zoho Mail or Microsoft 365 (MX, SPF), single records (A, AAAA, CNAME, TXT, MX, CAA), check propagation, undo a change from a snapshot, free SSL. Triggers: set up Google Workspace email, add an A record, point my subdomain, verify my domain with a TXT record, did my DNS change propagate, undo my DNS change, issue a free SSL certificate."
---

# DNS and email setup

## Look first

- `dns_list_zones`: the user's zones. These are the free Hostino DNS zones and the DNS of their hosting services.
- `dns_list_records`: the current records of a zone. Show the user what exists before changing anything.

## Change records

- **Templates:** `dns_apply_template` sets common records in one go:
  - `google-workspace`, `zoho-mail` and `microsoft-365` set MX and SPF (merged into an existing SPF);
  - `github-pages`, `vercel` and `netlify` point the site;
  - `dmarc` adds a DMARC policy.

  Without `apply` it only **previews**: show the records it replaces to the user, then call it again with `apply=true`.
- **One record:** `dns_set_record`.
  - Passing `content` **adds** one value.
  - Passing `contents` **replaces** the whole record set, which needs the user's yes.
  - Use `dns_delete_record` to remove one.
- Changes to the apex `A`, `NS` or `MX` records can break the site or email. Always confirm them first.
- A **snapshot** is taken automatically before every change.

## Check and undo

- **Propagation:** `dns_check_propagation` checks whether a change is visible everywhere.
- **Undo a change:**
  1. `dns_list_snapshots` lists the saved snapshots;
  2. `dns_snapshot_diff` shows what changed since one of them;
  3. `dns_restore_snapshot` restores it (confirm first).
- **Zones:**
  - `dns_add_zone` adds a zone;
  - `dns_zone_status` checks whether the domain's nameservers point to Hostino;
  - `dns_export_zone` exports a zone.

## SSL

`ssl_issue_certificate` issues a free certificate. The domain's DNS must be on Hostino, because validation uses a DNS record. Other tools:
- `ssl_certificate_status` checks a certificate;
- `ssl_renew_certificate` renews one;
- `ssl_download_certificate` downloads one;
- `ssl_check_site` checks the live certificate of any site.
