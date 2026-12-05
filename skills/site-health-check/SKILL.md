---
name: site-health-check
description: "Check a Hostino site: reachable from Iran and Germany, open service ports, email DNS (MX, SPF, DKIM), last backup, SSL certificate, Lighthouse speed and SEO. Triggers: is my site down, is my site reachable from Iran, why is my site slow, check my SEO, run Lighthouse, is my SSL valid, is my email DNS right."
---

# Site health check

| Question | Tool | What it returns |
|---|---|---|
| Is it up? | `site_health` | HTTP status from Iran and Germany, ping, open service ports, mail DNS (MX, SPF, DKIM) and the latest backup date |
| How fast? | `site_audit` | Lighthouse scores for performance, SEO, accessibility and best practices. Takes 30 to 90 seconds; tell the user to wait |
| SEO problems? | `seo_check` | Title, meta, headings, robots, sitemap and similar, with what to fix |
| SSL? | `ssl_check_site` | The live certificate: valid or not, issuer, names and days left |

## How to answer

1. Run the checks that match the question. "Is my site down?" is `site_health` first.
2. Lead with the answer ("reachable from Iran and Germany"), then list problems by impact, each with a concrete fix.
3. If the site has a Hostino service, `list_services` and `get_service` give its id. If it runs WordPress, offer the `wordpress-maintenance` skill. If it is a Node.js app with errors, `get_deployment_logs` from the `deploy-to-hostino` skill.
