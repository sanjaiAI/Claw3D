# Claw3D on k3s — deployment notes

Self-hosted Claw3D Studio on a small k3s node (sanjai-vm-1), starting in
demo-gateway mode, reachable over HTTPS behind a login.

## Architecture

One pod in namespace `claw3d`, pinned to the `sanjai-vm-1` node, with three
containers that talk over localhost:

| Container | Image | Role |
|---|---|---|
| `studio` | `ghcr.io/sanjaiAI/claw3d:sanjai-k3s-deploy` | Claw3D Studio (Next.js + custom server) on port 3000 |
| `demo-gateway` | same image, `node server/demo-gateway-adapter.js` | Mock OpenClaw-style gateway on `ws://127.0.0.1:18789` with demo agents |
| `auth-proxy` | `nginx:1.27` | HTTP basic auth on port 8080; injects the `studio_access` cookie Studio's access gate expects, and proxies HTTP + WebSocket upgrades to Studio |

Plus:

- A `claw3d-tunnel` deployment running `cloudflared` with a Cloudflare quick
  tunnel, giving a public `https://*.trycloudflare.com` URL. The tunnel
  origin points at the Service ClusterIP (`http://10.43.153.197:8080`)
  because CoreDNS on this node intermittently fails lookups; if the Service
  is recreated, update the ClusterIP in the tunnel args (or switch back to
  `claw3d.claw3d.svc.cluster.local` once DNS is healthy).
- A 1 Gi `local-path` PVC mounted at `/data`; Studio settings live at
  `/data/openclaw/claw3d/settings.json` (`OPENCLAW_STATE_DIR=/data/openclaw`)
  and survive pod restarts.
- Studio runs with `STUDIO_ACCESS_TOKEN` (from the Secret below),
  `UPSTREAM_ALLOWLIST=127.0.0.1,localhost` (required in production, or the
  gateway proxy refuses upstream connections), and runtime gateway defaults
  `CLAW3D_GATEWAY_URL=ws://127.0.0.1:18789` +
  `CLAW3D_GATEWAY_ADAPTER_TYPE=demo`, so a fresh pod connects to the demo
  gateway with no manual setup. `NODE_OPTIONS=--max-old-space-size=320`
  keeps Studio inside the node's small memory budget.

Why the nginx proxy exists: Studio's access gate checks a `studio_access`
cookie, but the app has no login flow to issue that cookie. nginx provides
the login prompt (basic auth) and injects the cookie server-side, so the
token itself never reaches the browser.

## Create the secret

Generate fresh values on the node; never commit them:

```bash
kubectl create namespace claw3d

STUDIO_TOKEN=$(openssl rand -hex 24)
BASIC_PASS=$(openssl rand -base64 18 | tr -d '/+=' | cut -c1-16)
printf 'sanjai:%s\n' "$(openssl passwd -apr1 "$BASIC_PASS")" > /tmp/htpasswd

kubectl -n claw3d create secret generic claw3d-secrets \
  --from-literal=studio-token="$STUDIO_TOKEN" \
  --from-file=htpasswd=/tmp/htpasswd

echo "basic-auth password: $BASIC_PASS"   # save this in your password manager
rm -f /tmp/htpasswd
```

The manifest references the Secret keys `studio-token` and `htpasswd`; it
contains no secret values itself.

## Apply

```bash
kubectl apply -f deploy/k3s/claw3d-k3s.yaml
kubectl -n claw3d rollout status deployment/claw3d
kubectl -n claw3d logs -l app=claw3d-tunnel | grep trycloudflare
```

Open the printed `https://*.trycloudflare.com` URL and sign in with the
basic-auth username/password above. Note the quick-tunnel URL changes if
the tunnel pod restarts.

## Point Studio at a real OpenClaw gateway

Demo mode needs no runtime. For real agents, run an OpenClaw Gateway (or
Hermes with the bundled adapter) reachable from the Studio pod, then set
Studio's gateway settings either way:

- In the Studio connect screen, choose the backend (`OpenClaw`, `Hermes`,
  `Demo`, …) and enter the gateway URL (e.g. `ws://127.0.0.1:18789` for a
  same-pod/same-node gateway) and its token.
- Or via the settings API:

  ```bash
  curl -u sanjai:<basic-auth-password> \
    -X PUT https://<studio-host>/api/studio \
    -H 'Content-Type: application/json' \
    -d '{"gateway":{"url":"ws://127.0.0.1:18789","token":"<gateway-token>","adapterType":"openclaw"}}'
  ```

Remember Studio opens the upstream WebSocket server-side, so the gateway
URL must be reachable from the Studio pod, not from your browser. If the
gateway lives outside the pod, add its host to `UPSTREAM_ALLOWLIST` in the
manifest and re-apply.

## The next.config.mjs fix

This branch replaces `next.config.ts` with an equivalent `next.config.mjs`
(same security headers, same config semantics; ESM `__dirname` via
`fileURLToPath(import.meta.url)`).

Why: the production Docker image copies `next.config.ts` into the runner
stage but installs production dependencies only, and `typescript` is a
devDependency. At startup Next.js then tries to yarn-install TypeScript to
transpile the config, which fails in restricted-egress environments and
crashes Studio (`Failed to transpile "next.config.ts"`). A plain `.mjs`
config needs no TypeScript at runtime, so the image starts cleanly with no
network access. If upstream later moves `typescript` to dependencies or
ships a JS config, this change can be dropped.

## Permanent domain

The quick tunnel is for evaluation. For a stable public domain:

1. **Named Cloudflare Tunnel** (recommended): create a tunnel in
   Cloudflare Zero Trust, point its public hostname (e.g.
   `claw3d.example.com`) at `http://claw3d.claw3d.svc.cluster.local:8080`,
   and run `cloudflared` with the tunnel token instead of `--url`. HTTPS
   is terminated by Cloudflare; no inbound ports open on the VM.
2. **DuckDNS + Caddy**: point a free DuckDNS hostname at the VM's public
   IP, open TCP 443 in the cloud security list, and run Caddy (host or
   pod) reverse-proxying to the `claw3d` Service; Caddy obtains and
   renews a Let's Encrypt certificate automatically.

Plain HTTP on a public hostname will not work: the app sends
`upgrade-insecure-requests` in its Content-Security-Policy and an HSTS
header in production, so browsers will try to upgrade every asset and
WebSocket request to HTTPS. Serve Studio over HTTPS (tunnel or TLS
reverse proxy) — the nginx basic-auth layer stays behind it either way.
