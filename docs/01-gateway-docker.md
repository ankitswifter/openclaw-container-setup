# Gateway in Docker

The OpenClaw **gateway** is the long-lived process that serves the Control UI and coordinates sessions. The supported path is the upstream container image (`ghcr.io/openclaw/openclaw`).

## Volumes and file ownership

The gateway runs as the **`node` user (UID 1000)** inside the container. Config and workspace are bind-mounted:

| Host path (you choose) | Container path | Contents |
|------------------------|----------------|----------|
| `OPENCLAW_CONFIG_DIR` | `/home/node/.openclaw` | `openclaw.json`, device pairing, model auth material |
| `OPENCLAW_WORKSPACE_DIR` | `/home/node/.openclaw/workspace` | Repos, skills, files agents work on |

On the host, create directories and chown before the first run:

```bash
mkdir -p "$OPENCLAW_CONFIG_DIR" "$OPENCLAW_WORKSPACE_DIR"
sudo chown -R 1000:1000 "$OPENCLAW_CONFIG_DIR" "$OPENCLAW_WORKSPACE_DIR"
```

If ownership is wrong, onboarding and writes from the gateway will fail with permission errors.

## First-time onboarding

Run the CLI **once** against the same volumes so config lands on the host:

```bash
docker compose run --rm openclaw-cli onboard --mode local --no-install-daemon
```

The `openclaw-cli` service should use **`network_mode: service:openclaw-gateway`** so it shares localhost with the gateway container (upstream pattern).

## Ports

Default mappings:

- **18789** — HTTP Control UI and related HTTP endpoints
- **18790** — bridge / secondary channel (expose if your setup requires it)

Set `OPENCLAW_GATEWAY_BIND` appropriately for your threat model (`lan` is common on a trusted dev machine). See upstream docs for production hardening.

## Health and restarts

Use the upstream-style **healthcheck** on `GET /healthz` so dependent services (like a node host) start only after the gateway is ready.

After changing `.env` secrets or model credentials, recreate the gateway:

```bash
docker compose up -d --force-recreate openclaw-gateway
```

## Model authentication (environment)

OpenClaw can use several Anthropic-related credentials. Typical patterns:

- **API key:** `ANTHROPIC_API_KEY`
- **OAuth / long-lived token:** `ANTHROPIC_OAUTH_TOKEN` (some setups also set `CLAUDE_CODE_OAUTH_TOKEN` and forward it)
- **Session-style keys:** `CLAUDE_AI_SESSION_KEY` and related vars documented in [Anthropic provider](https://docs.openclaw.ai/providers/anthropic)

Never commit real values; use `.env` (gitignored) or your secret manager.

## CLI one-shots

Examples:

```bash
docker compose run --rm openclaw-cli models status
docker compose run --rm openclaw-cli devices list
docker compose run --rm openclaw-cli dashboard --no-open
```

Start **only** `openclaw-gateway` for steady state so the CLI service is not left running unless you want it.
