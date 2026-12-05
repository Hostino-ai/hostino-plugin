# Hostino plugin for Claude Code, Cursor and Gemini CLI

Manage your [Hostino](https://www.hostino.ai) account from your editor: deploy Node.js and Next.js apps, keep WordPress up to date, set up DNS and email, renew domains, check site health and run GPU pods. Each one is a single request in plain words.

The plugin connects the hosted [Hostino MCP server](https://github.com/Hostino-ai/hostino-mcp) (`https://mcp.hostino.ai/mcp`, browser sign-in, nothing to install). It also adds skills that teach the agent the safe way to do each job on Hostino.

## Install

### Claude Code

```
/plugin marketplace add Hostino-ai/hostino-plugin
/plugin install hostino@hostino
```

Then run `/mcp`, choose `hostino`, then **Authenticate**, and sign in with your Hostino account in the browser.

### Gemini CLI

```bash
gemini extensions install https://github.com/Hostino-ai/hostino-plugin
```

Restart Gemini CLI, then run `/mcp auth hostino` and sign in with your Hostino account in the browser.

The extension adds these commands:

| Command | What it does |
|---|---|
| `/hostino:deploy` | Deploy the current project to your Node.js hosting |
| `/hostino:renewals` | Domains and services that expire in the next 30 days |
| `/hostino:health <site>` | Reachability from Iran and Germany, SSL, speed and SEO |
| `/hostino:wp-update <site>` | Back up, then update a WordPress site |

### Cursor

The plugin ships the Cursor manifest (`.cursor-plugin/`), rules and skills. Until it is listed in the Cursor marketplace:

1. Add the MCP server with one click: [Add to Cursor](https://cursor.com/en/install-mcp?name=hostino&config=eyJ1cmwiOiJodHRwczovL21jcC5ob3N0aW5vLmFpL21jcCJ9).
2. Copy the `rules/` folder of this repository into your project's `.cursor/rules/`.

## Skills

| Skill | Use it for |
|---|---|
| [`deploy-to-hostino`](skills/deploy-to-hostino/SKILL.md) | Deploy a Node.js or Next.js project; fix failed builds; env vars, MySQL database, rollback |
| [`wordpress-maintenance`](skills/wordpress-maintenance/SKILL.md) | Back up, update, scan, optimize, restore WordPress |
| [`email-dns-setup`](skills/email-dns-setup/SKILL.md) | Google Workspace / Zoho / Microsoft 365 email records, single records, propagation, undo, free SSL |
| [`domains-and-renewals`](skills/domains-and-renewals/SKILL.md) | What expires when, availability, nameservers, renewals and invoices |
| [`site-health-check`](skills/site-health-check/SKILL.md) | Reachability from Iran and Germany, Lighthouse, SEO, SSL, email DNS |
| [`gpu-pods`](skills/gpu-pods/SKILL.md) | GPU availability and prices, create, stop and remove pods |

## Safety

- **The agent asks before acting:** the skills and the Cursor rule [`confirm-destructive-actions`](rules/confirm-destructive-actions.mdc) make the agent confirm with you before anything that removes, overwrites or costs money.
- **Payments need you:** purchases and payments always need a phrase **you** type with the exact amount. The agent never types it for you.
- **Revoking access:** you can see and revoke what the plugin connected in the Hostino panel (**API / MCP**) or at [auth.hostino.ai/app](https://auth.hostino.ai/app).

## Try

```
Deploy this project to my Hostino Node.js hosting.
When do my domains renew?
Update my WordPress site safely and tell me what changed.
Set up Google Workspace email on example.com; show me the changes first.
```

## License

[MIT](LICENSE)
