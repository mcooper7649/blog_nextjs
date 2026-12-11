---
title: 'Coolify: Self-Host Your Deployments and Skip the Platform Tax'
date: '2026-12-11'
image: cover.jpg
excerpt: Run your own Heroku-style deployment platform on a cheap VPS — automatic SSL, GitHub webhooks, database management, and no per-seat pricing.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A heavy wooden control panel with glowing brass gauges and toggle switches mounted into a stone wall, a single vermilion power lever at its center.'
---

Vercel and Netlify are genuinely good products. But at some point — when you need a persistent server, a database that is not managed-only, or a team plan that charges per seat — a self-hosted alternative starts looking attractive.

Coolify is an open-source platform that runs on any Linux server and gives you a Heroku/Netlify-style UI on top of Docker. Push code and it builds and deploys the container. Add an environment variable and it restarts cleanly. Enable SSL and it runs certbot. Everything on hardware you control.

## What You Need

- A Linux VPS (2 vCPU, 2 GB RAM minimum; 4 GB is comfortable)
- Ubuntu 22.04 or any recent Debian-based distro
- A domain with an A record pointing to the server's IP

## Installing Coolify

Coolify ships as a Docker Compose stack. The official installer handles Docker if it is not already present:

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

The script pulls the Coolify images and starts the stack. After about a minute the dashboard is live on port 8000. Set an admin email and password on first visit, then configure a domain and Let's Encrypt certificate so the UI itself runs over HTTPS.

Under the hood Coolify runs a Traefik reverse proxy that handles routing and TLS for every service on the server. You never write Nginx config by hand.

## Three Core Concepts

**Servers** are the machines Coolify deploys to. The local server is registered automatically. You can add remote servers over SSH, so one Coolify instance can manage several boxes.

**Projects** group related resources. Think of a project as a workspace: a Next.js app, its Postgres database, and a Redis instance live in the same project and share a private Docker network.

**Resources** are the things running inside a project: an application (any Git repo or Docker image), a managed database, or a one-click service template.

## Deploying a Next.js App

Connect a GitHub account in **Settings → Sources**, then create a new Application resource and select your repository and branch.

Coolify looks for a `Dockerfile` at the repo root. If it does not find one it uses Nixpacks, which auto-detects the framework and builds a sensible image with no configuration required. For a standard Next.js app Nixpacks runs `npm install && next build` and wraps the output in a minimal Node container.

Set the port Coolify should route traffic to — `3000` for Next.js — and add environment variables. Each variable is stored encrypted and can be scoped to build-time (available during `docker build`) or runtime (injected at container start).

Assign a domain. Coolify provisions a Let's Encrypt certificate automatically and updates Traefik's routing rules. No manual proxy configuration.

Click **Deploy**. The build log streams live:

```
Nixpacks 1.x — detected framework: nextjs
Installing packages...
> next build
  ✓ Compiled successfully
  ✓ Generating static pages (14/14)
Build complete.
Container started on port 3000.
```

A GitHub webhook is registered automatically, so every push to the configured branch triggers a new deployment. The old container stays alive until the new one passes its health check, giving you zero-downtime rolling updates.

## Adding a Database

Inside the same project add a new Resource → Database → PostgreSQL. Coolify starts a container, generates a random password, and shows you the internal connection string.

Mark it as **internal** so it is not exposed on a public port, then paste the connection string into your application's environment variables. Because both containers live in the same project network, the app reaches Postgres by the service's hostname — no IP address needed.

Coolify can run `pg_dump` on a schedule and push the archive to any S3-compatible bucket. Configure the schedule and credentials in the database's **Backups** tab.

## Persistent Storage

Applications that write files — uploads, a SQLite database, a build cache — need a named volume. Add a mount in the application's **Storage** settings:

| Field | Value |
|---|---|
| Name / host path | `uploads_data` |
| Container path | `/app/uploads` |

Coolify creates the Docker volume and re-mounts it on every deploy, so files survive container restarts and redeployments.

## Other Built-in Features

**Preview deployments** — enable them on a repository and every pull request gets its own ephemeral URL backed by its own container. The URL is posted as a GitHub status check.

**Resource limits** — cap CPU shares and memory per container. Useful on a shared server where you want to prevent one runaway service from starving others.

**One-click service templates** — Plausible Analytics, Umami, Minio, Uptime Kuma, n8n, Gitea, Vaultwarden, and dozens of others can be deployed from a pre-built Compose template with a single click and a domain assignment.

**Notifications** — connect SMTP, a Discord webhook, Slack, or Telegram and get alerted on deploy success, failure, or high server load.

## Limitations Worth Knowing

Coolify does not manage horizontal scaling across nodes. If a single server is not enough, you handle that yourself — multiple servers behind a load balancer, or a move to Kubernetes. It is a single-server orchestrator, not a cluster manager.

For repositories with an unusual layout (a monorepo where the app lives in a subdirectory, a custom Dockerfile path), you configure the build context and Dockerfile location manually in the application's **Build** settings.

The build runner runs on the same server as your app, so a large monorepo build will spike CPU. If your build is heavy, consider a larger VM or setting up a remote builder.

## Is It Worth It?

If you already run Docker Compose services on a VPS, Coolify replaces the manual `git pull && docker compose up --build` cycle with webhooks, real-time build logs, SSL automation, deployment history, and a rollback button.

Total cost is whatever your VPS costs — often $5–$12 per month on DigitalOcean, Hetzner, or Vultr — compared to a managed platform billing per seat or per bandwidth gigabyte.

The project is actively maintained, the community is on Discord, and the codebase (Laravel API + React frontend) is fully open on GitHub if you need to debug something or contribute.

For homelab use, side projects, and small production workloads where the goal is full control without learning Kubernetes, it is a practical middle ground.
