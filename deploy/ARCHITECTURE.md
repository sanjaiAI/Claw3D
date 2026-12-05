# Sanjai VM — Deployment Overview

Last updated: 2026-12-05 (morning IST). Host: **sanjai-vm-1** (Oracle Cloud free tier, `140.245.201.199`, 951 MiB RAM + 2 GiB swap). Everything runs on this one VM in Docker plus one host service; k3s is stopped (data retained, restartable). **Sanjai-only architecture (owner decision 2026-12-05):** the Claw3D Docker stack and the OpenClaw gateway both run on sanjai-vm-1. An earlier experiment that moved the gateway to a second VM (prabhu-vm-1) behind an SSH tunnel was halted by the owner on 2026-12-05; that VM's gateway is stopped and out of scope unless the owner explicitly re-authorizes it.

## Request flow

```
Visitor
  │
  ├─ https://sanjai.publicvm.com ──► Caddy (443, Let's Encrypt)
  │                                     └─► oauth2-proxy (127.0.0.1:4180, Google, 1-email allowlist)
  │                                           └─► claw3d-auth nginx (127.0.0.1:8081, studio_access cookie)
  │                                                 └─► Claw3D Studio ──► OpenClaw Gateway (same host, ws://172.17.0.1:18789) ──► ChatGPT Plus
  │
  ├─ http://140.245.201.199 / virtualsanjai.run.place ──► 302 to https://sanjai.publicvm.com
  │
  └─ http://sanjai.is-a.dev / sanjai.aclclouds.online ──► Apache landing page (is-a.dev PR preview)
```

Claw3D settings (`~/claw3d/data/openclaw/claw3d/settings.json`) target the local gateway at `ws://172.17.0.1:18789`. The `openclaw-tunnel` SSH unit that briefly served port 18789 from the second VM is **stopped and disabled** (2026-12-05).

## Containers (Docker)

| Container | Role | Where |
|---|---|---|
| `claw3d-studio` | Claw3D Studio UI (fork image `ghcr.io/sanjaiai/claw3d:sanjai-k3s-deploy`) | compose `~/claw3d/` |
| `claw3d-demo` | Demo gateway sidecar — **stopped**; the real OpenClaw gateway is in use | compose `~/claw3d/` |
| `claw3d-auth` | nginx login proxy on `127.0.0.1:8081`, injects `studio_access` cookie | compose `~/claw3d/` |
| `claw3d-tunnel` | Cloudflare quick tunnel — **stopped 2026-12-04** once the permanent hostname + Google gate went live (would otherwise bypass the gate) | compose `~/claw3d/` |
| `claw3d-caddy` | HTTPS terminator for `sanjai.publicvm.com` (TLS-ALPN-01) | compose `~/claw3d-auth/` |
| `claw3d-oauth2-proxy` | Google sign-in gate, single-email allowlist → `127.0.0.1:8081` | compose `~/claw3d-auth/` |
| `sanjai-site` | Apache landing page + `/esp/` bridge route, host port 80, vhost-routed | `~/sanjai-site/` |

Host service: **OpenClaw Gateway** (systemd user service `openclaw-gateway`, port 18789, token auth, not externally reachable) — connects Claw3D to ChatGPT Plus via Codex subscription sign-in (device-code flow, completed 2026-12-04). Verified gateway configuration (2026-12-05): primary model `openai/gpt-6-astra`, `gateway.resources.memoryBudgetMiB=1300`, Codex `appServer.requestTimeoutMs=900000`, `homeScope=agent`, `codexDynamicToolsLoading=direct`. The Plus OAuth profile (`openai:virtualsanjai@gmail.com`) expires **2026-12-14**; a refresh/re-login may be needed after that.

## Verification (2026-12-05, sanjai-only)

- Gateway `/readyz` returns ready on sanjai-vm-1.
- Real ChatGPT Plus reply through the gateway confirmed 2026-12-05 03:21 UTC (an earlier local proof on 2026-12-04 17:48 UTC returned `CLAW3D PLUS TEST OK`).
- All 7 grocery agents created on the sanjai gateway; Shopping Manager smoke test passed 2026-12-05 03:33 UTC.

**Reliability caveat:** the free-tier host is heavily throttled at times (OCI CPU steal), so gateway warm-up takes several minutes and agent turns can take minutes. The gateway's stall watchdog kills the process after a ~300s main-thread stall, so avoid parallel heavy work on the VM while it warms up.

## Grocery Shopping Company (agents)

Seven OpenClaw agents live in the one Claw3D office; definitions are versioned in this repo under `agents/grocery-shopping-company/` (README + blueprint). V1 is **summary-only**: agents build a cart comparison across Zepto, Amazon Now, Flipkart Minutes, Blinkit, BigBasket, and Swiggy Instamart and present Cheapest / Balanced / Best Quality views in tables — no ordering, no payment, single-app baskets only.

1. Shopping Manager
2. Quick-Commerce Scout (Blinkit, Zepto, Swiggy Instamart, Flipkart Minutes)
3. Value/Bulk Scout (BigBasket, Amazon Now)
4. Quality & Brand Agent
5. Offers & Coupons Agent
6. Cart Optimizer
7. Summary & Memory Agent

## Domains & DNS

| Name | Points to | Serves |
|---|---|---|
| `sanjai.publicvm.com` | A → 140.245.201.199 | Claw3D behind Google gate (permanent address) |
| `sanjai.is-a.dev` | A → 140.245.201.199, proxied (pending PR merge) | Landing page now; `claw3d.sanjai.is-a.dev` planned after merge |
| `sanjai.aclclouds.online` | A → 140.245.201.199 | Landing page (PR preview) |
| `virtualsanjai.run.place` | A → 140.245.201.199 | Redirects to https://sanjai.publicvm.com (spare) |
| `140.245.201.199` (IP) | — | Redirects to `https://sanjai.publicvm.com` |

## Network

- OCI security list ingress (stateful, 0.0.0.0/0): TCP 22, 80, 443 (+ 6443 from prabhu-vm only, legacy k3s — inert while k3s is stopped).
- Host iptables: ACCEPT 80 + 443 (saved to `/etc/iptables/rules.v4`), plus a bridge-traffic ACCEPT so the studio container can reach the gateway on 18789.
- Only 80/443 face the internet for web; Claw3D internals bind to loopback.

## Repos (GitHub, account `sanjaiAI`)

| Repo | Purpose |
|---|---|
| `sanjaiAI/Claw3D` (branch `sanjai-k3s-deploy`) | Fork with startup-bug fix, Docker image build, `deploy/` manifests, grocery agent definitions |
| `sanjaiAI/register` (branch `add-sanjai-domain`) | is-a.dev registration; PR [is-a-dev/register#64157](https://github.com/is-a-dev/register/pull/64157) |
| Google Cloud project `claw3d-gate` | OAuth client for the Google gate (consent: External, Testing, 1 test user) |

## Secrets (locations only — values never in docs/chat)

- Claw3D basic-auth: retired 2026-12-04 (Google gate verified with AuthSuccess for the allowlisted account); old creds file `~/claw3d/credentials.txt` (600) kept for rollback.
- Google OAuth client secret + cookie secret: `~/claw3d-auth/oauth2.env` (600).
- OpenClaw auth/config: `~/.openclaw/` (600 files).

## Stopped on purpose (Claw3D-only mode)

- k3s (stopped + disabled 2026-12-04; state retained under `/var/lib/rancher/k3s`)
- GitHub Actions runner on sanjai-vm-1 (stopped + disabled)
- Google Drive rclone mount (stopped + unmounted)
- ESP bridge `esp-bridge.service` (stopped + disabled 2026-12-04; `/esp/` returns 503)
- `openclaw-tunnel` SSH unit (stopped + disabled 2026-12-05; gateway is local again)
- prabhu-vm-1 OpenClaw gateway (stopped 2026-12-05; out of scope unless re-authorized)

## Pending

1. ~~Google gate~~ — done 2026-12-04: secret refilled, sign-in verified, basic-auth dropped, redirects switched, tunnel stopped.
2. ~~ChatGPT Plus wiring + grocery agents~~ — done 2026-12-05 on sanjai-vm-1 (see Verification above).
3. is-a.dev PR #64157 merge → register `claw3d.sanjai.is-a.dev`.
4. ChatGPT Plus OAuth profile refresh around its 2026-12-14 expiry.
5. Grocery app access design (web sessions for the six apps) and the first live grocery run.
