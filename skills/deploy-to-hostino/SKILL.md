---
name: deploy-to-hostino
description: "Deploy a Node.js or Next.js project to the user's own Hostino Node.js hosting and keep it running: pick the service, upload and build, follow the status, fix failed builds from the logs, set environment variables and secrets, create a MySQL database, roll back. Triggers: deploy this project, deploy to Hostino, publish my app, redeploy, my deploy failed, add an env var, my app needs a database, roll back."
---

# Deploy to Hostino

Ship a project that is on disk to the user's Hostino **Node.js hosting**. The app runs inside the customer's own cPanel account (Node 18, 20 or 22).

## Before the first deploy

Check the project:

- `package.json` at the project root.
- **Express, Fastify and other Node.js apps:**
  - the entry file is `main` in `package.json`, or `server.js` / `index.js` / `app.js` (or their `.mjs` versions);
  - the app must listen on `process.env.PORT`.
- **Next.js:** works as is (App and Pages Router). No custom server is needed.
- **Commit `package-lock.json`:** installs use an in-country mirror and are faster, and later deploys skip installing when the lock file has not changed.
- **Secrets:** never in code. `.env*` files are not uploaded; set the values with `set_app_env` after the deploy.

## Steps

1. **Pick the target:**
   - `list_deploy_targets` lists the user's services that can run Node.js and the apps already on them.
   - If there is none, suggest a plan with `list_plans` (category `nodejs_hosting`). Nothing is bought without the user.
2. **Confirm before overwriting:** if the target domain or path already has a live app, tell the user it will be replaced and wait for a yes.
3. **Start the deployment:**
   - Call `create_deployment` with the `service_id`, an `app_name`, and optional `domain` (a subdomain of the same cPanel account), `app_uri` (a path such as `api`) and `node_version`.
   - It returns a single-use upload URL and the exact shell command. Run that command **from the project root**, unchanged. It packs the project without `node_modules`, `.next`, `.git` or `.env*` files; the limit is 50 MB.
   - **On a path (`app_uri`):** the app receives the full path (for example `/api/users`). Before uploading, set `BASE_PATH=/api` with `set_app_env`. Express apps must strip that prefix from `req.url`; Next.js apps use it as `basePath` in `next.config.mjs`. The Hostino templates already do both.
   - **`node_version`:** it applies until the app's first successful deploy.
4. **Follow it:** poll `get_deployment_status` until `live` or `failed`. The previous version keeps serving until the new one is healthy, and comes back automatically if the new one fails.
5. **Report:** give the user the live URL.

## Deploy from GitHub

For a deploy on every push, suggest the [Hostino deploy action](https://github.com/Hostino-ai/deploy-action). It needs an API token with `deploy:read` and `deploy:write`, saved as a repository secret.

## When it fails

1. Read `get_deployment_logs`. The status answer may already include a diagnosis.
2. Fix the cause in the project, then deploy again.

| Log shows | Usual fix |
|---|---|
| `Cannot find module '…'` | Add the package to `dependencies` (not `devDependencies`) and commit `package-lock.json` |
| `Can't resolve './Components/…'` | Linux is case-sensitive: match the import path to the file name exactly |
| `Unsupported engine` | Deploy again with `node_version` 22, or the version in `engines` |
| `JavaScript heap out of memory`, or a build worker killed (`SIGABRT`) | The build needs more memory than the plan gives. Make the build lighter, or use a higher plan |
| `EADDRINUSE` / health check failed | Listen on `process.env.PORT` |
| `… is not defined` / `must be set` | Set the variable with `set_app_env` |
| `ETIMEDOUT`, `fetch failed` during install | Commit `package-lock.json` |

## After the deploy

- **Environment variables:**
  - `set_app_env` sets or removes them (stored encrypted, never shown back), and the app restarts without downtime.
  - `NEXT_PUBLIC_*` values are baked in at build time, so deploy again after changing them.
- **Database:**
  - `create_app_database` creates a MySQL database for the app and sets `DATABASE_URL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD` on it.
  - Use `process.env.DATABASE_URL` in the code (mysql2, Prisma, Drizzle).
- **Roll back:** `rollback_deployment` switches to the previous successful release in seconds, with no rebuild. Confirm with the user first.
- **Other tools:**
  - `restart_app` restarts the app;
  - `list_apps` shows the apps, their paths and env var names.
