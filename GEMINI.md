# Hostino

This extension connects the Hostino MCP server (`hostino`). For anything about the user's Hostino account (hosting, Node.js apps, WordPress, domains, DNS, SSL, GPU pods, invoices, support tickets), use the `hostino` tools.

- **Sign-in:** if the tools answer `401` or are missing, ask the user to run `/mcp auth hostino` and sign in with their Hostino account in the browser.
- **Read first:** start with a read tool (`list_services`, `list_domains`, `list_deploy_targets`, `dns_list_records`) and use the exact ids and names it returns.
- **Confirm before changing:** before anything that removes, overwrites or costs money, tell the user exactly what will change and wait for a clear yes. This includes tools such as `dns_delete_record`, `dns_restore_snapshot`, `wordpress_backup_restore`, `gpu_pod_terminate`, `rollback_deployment`, and a `create_deployment` onto a live app.
- **Payments need the user:** purchases, renewals and payments return a confirmation phrase. Show it and let the user type it. Never type or complete the phrase yourself.
- **Secrets:** never print or commit them. Set app secrets with `set_app_env`; `.env` files are not uploaded on deploy.
- **Errors:** include the `request_id` from an error when the user needs to contact Hostino support.

The skills in this extension (`deploy-to-hostino`, `wordpress-maintenance`, `email-dns-setup`, `domains-and-renewals`, `site-health-check`, `gpu-pods`) describe the safe step-by-step way to do each job.
