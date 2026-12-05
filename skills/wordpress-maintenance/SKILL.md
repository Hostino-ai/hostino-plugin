---
name: wordpress-maintenance
description: "Safe WordPress care on Hostino hosting: check versions and pending updates, back up, update core, plugins and themes, flush cache, security scan, maintenance mode, restore a backup. Triggers: update my WordPress, is my site up to date, back up my site, my site was hacked, clean up plugins, restore yesterday's backup, put my site in maintenance mode."
---

# WordPress maintenance

Work on the user's WordPress sites on Hostino hosting.

## Look first

- `wordpress_list_sites` lists the sites with WordPress version, latest version and whether they are outdated.
- `wordpress_site_info`, `wordpress_plugins` and `wordpress_themes` show what one site has and which updates are pending.

## Update safely

1. **Back up:** `wordpress_backup_create`, then follow it with `wordpress_job_status` (kind `backup`) until it is done. `wordpress_backup_status` shows the date and size of the latest backup. Never update without a fresh backup.
2. **Update:** `wordpress_update` (core, plugins, themes).
3. **Clean up:** `wordpress_cache_flush`.
4. **Report:** tell the user what changed. If the site looks broken, offer `wordpress_backup_restore` (confirm first; it overwrites the site).

## Other tasks

| Task | Tools | Notes |
|---|---|---|
| Suspicious changes | `wordpress_security_scan` | Compares core and plugin files with the wordpress.org checksums; premium plugins may show up without being hacked |
| Remove inactive plugins | `wordpress_plugin_manage` | Confirm with the user first |
| Install a plugin | `wordpress_install_plugin` | |
| Maintenance mode | `wordpress_maintenance` | Tell the user the site is offline for visitors until it is turned off |
| Speed up | `wordpress_optimize` | PHP, database, JS, CSS and image optimization in the background; back up first, follow with `wordpress_job_status` |
| Change settings | `wordpress_settings`, `wordpress_update_settings` | |
| Admin users | `wordpress_admins` | |
| Log in to wp-admin | `wordpress_login_link` | Single-use link; only when the user asks |
| New WordPress | `wordpress_install`, then `wordpress_install_status`, then `wordpress_login_link` | On the service's domain or a subdomain (optionally a folder); Persian by default; the admin password is never shown |
