# OpenClaw: container and remote-machine setup guide

This repository documents **how to run [OpenClaw](https://github.com/openclaw/openclaw) in Docker**, how a **node host** container fits next to the gateway, and how to think about **remote machines** (VMs, another laptop, or a CI-style host) in the same topology.

It is **documentation and copy-paste examples** only. It does not ship application code from any private product. Extend the examples for your own stacks (Java, Go, extra CLIs, and so on).

## Official starting points

- [OpenClaw Docker install](https://docs.openclaw.ai/install/docker)
- [Anthropic provider / auth](https://docs.openclaw.ai/providers/anthropic)
- Upstream [docker-compose.yml](https://github.com/openclaw/openclaw/blob/main/docker-compose.yml)

## What “OpenClaw in containers” usually means

| Layer | Role |
|--------|------|
| **Gateway** | Web UI, WebSocket bridge, session state. Runs the published `ghcr.io/openclaw/openclaw` image. |
| **CLI (one-shot)** | Same image, `network_mode: service:openclaw-gateway`, for `onboard`, `devices`, `dashboard`, etc. |
| **Node host** (optional) | A **separate** container (often **your own Dockerfile**) that runs `openclaw node run` and connects to the gateway over the Docker network. Used when agents need a Linux environment with **build tools**, **Docker CLI** (host socket), or a **different user** than the gateway’s `node` user. |
| **Remote machine** | A real VM or bare metal (cloud Mac, Linux VM, spare laptop) running Docker **or** SSH-only workflows. It may host the **same** compose stack, or only the node/build workload while the gateway runs elsewhere. |

```mermaid
flowchart LR
  subgraph docker_host["Docker host"]
    GW[openclaw-gateway]
    CLI[openclaw-cli one-shots]
    NH[openclaw-node-host optional]
  end
  Browser[Browser Control UI] --> GW
  CLI -. shares network .- GW
  NH -->|ws to gateway| GW
  subgraph remote["Remote machine optional"]
    RBuild[git / builds / docker]
  end
  NH --> RBuild
```

## Docs in this repo

| Document | Topics |
|----------|--------|
| [docs/01-gateway-docker.md](docs/01-gateway-docker.md) | Volumes, uid 1000, onboarding, ports, health, model env vars |
| [docs/02-node-host-container.md](docs/02-node-host-container.md) | Why a node host, `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS`, docker.sock, workspace alignment |
| [docs/03-remote-machine-and-networking.md](docs/03-remote-machine-and-networking.md) | VM layout, SSH tunnels, firewall rules, splitting gateway vs builder |

## Examples

All files under `examples/` are templates: copy them, set **absolute** paths in `.env`, and adjust image names or build contexts.

| File | Purpose |
|------|---------|
| [examples/docker-compose.gateway.yml](examples/docker-compose.gateway.yml) | Gateway + CLI service (upstream-style) |
| [examples/docker-compose.gateway-and-node-host.yml](examples/docker-compose.gateway-and-node-host.yml) | Adds a node-host service built from `examples/node-host/Dockerfile` |
| [examples/.env.example](examples/.env.example) | Environment template |
| [examples/node-host/Dockerfile](examples/node-host/Dockerfile) | Minimal educational image: Node + global `openclaw`, optional Docker CLI |

## Quick start (gateway only)

```bash
cd examples
cp .env.example .env
# Edit .env: absolute OPENCLAW_* paths, OPENCLAW_GATEWAY_TOKEN, model auth

set -a && source .env && set +a
mkdir -p "$OPENCLAW_CONFIG_DIR" "$OPENCLAW_WORKSPACE_DIR"
sudo chown -R 1000:1000 "$OPENCLAW_CONFIG_DIR" "$OPENCLAW_WORKSPACE_DIR"

docker compose --env-file .env -f docker-compose.gateway.yml run --rm openclaw-cli onboard --mode local --no-install-daemon
docker compose --env-file .env -f docker-compose.gateway.yml up -d openclaw-gateway
```

Then open the Control UI at `http://127.0.0.1:18789/` (or the host/port you mapped). Use the official docs for [devices](https://docs.openclaw.ai/cli/devices) and [dashboard](https://docs.openclaw.ai/web/dashboard) if pairing is required.

### Gateway + node host

From `examples/`, merge the override file (builds `examples/node-host/Dockerfile`). Set `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1` in `.env` unless you have terminated TLS end-to-end on the Docker network.

```bash
docker compose --env-file .env -f docker-compose.gateway.yml -f docker-compose.gateway-and-node-host.yml up -d --build
```

Create the node config subdirectory on the host once (Compose mounts `…/node-host` under your config dir):

```bash
mkdir -p "${OPENCLAW_CONFIG_DIR}/node-host"
```

## License

MIT — see [LICENSE](LICENSE).
