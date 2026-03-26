# Node host container

A **node host** is a separate container that runs `openclaw node run` and connects to the gateway. Use it when you want:

- **Different tooling** than the gateway image (JDK, Maven, language SDKs, static analyzers).
- **Docker builds** from inside automation, by mounting the **host** `docker.sock` and installing **Docker CLI only** in the node image (not Docker-in-Docker unless you deliberately choose that).
- **Isolated identity** (`root` in the node container vs `node` in the gateway) while still sharing the **same workspace tree** with the gateway via a shared bind mount.

## Relationship to the gateway

On a single Docker Compose network, the gateway service has a **DNS name** (for example `openclaw-gateway`). The node process connects to that host and port:

```text
openclaw node run --host openclaw-gateway --port 18789
```

The gateway must be **healthy** before the node starts (`depends_on` with `condition: service_healthy` in Compose).

## WebSocket security flag

On a **private Docker bridge network**, many setups use **plaintext** `ws://` between node and gateway. OpenClaw may require explicitly allowing that:

```bash
OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1
```

Treat this as **trust-boundary documentation**: only set it when the node and gateway share an isolated network. Do not expose the gateway to the public internet without TLS and proper auth.

## Volumes

A common pattern (adjust to your layout):

| Mount | Purpose |
|-------|---------|
| `${OPENCLAW_WORKSPACE_DIR}:/workspace` (or gateway-equivalent path) | Same files the agent mutates from the gateway workspace |
| `${OPENCLAW_CONFIG_DIR}/node-host:/root/.openclaw` | Persistent node identity separate from gateway config |
| `/var/run/docker.sock:/var/run/docker.sock` | Docker CLI in the node container drives the **host** engine |

Align the **workspace** path with whatever path your agents and tools expect (for example the gateway uses `/home/node/.openclaw/workspace`; a node container might use `/workspace` if you standardize scripts on that).

## Building your own node image

The [examples/node-host/Dockerfile](../examples/node-host/Dockerfile) in this repo is a **minimal teaching image**: Ubuntu + Node + global `openclaw`, plus Docker CLI. Add layers for your stack (Java, Go, Python, `claude` CLI, and so on).

Pin versions in production (`openclaw@x.y.z`, base image digests) so rebuilds are reproducible.

## When you do not need a node host

If the gateway container already has everything your workflows need, skip the node host and run agents only against the gateway workspace. The node host is optional complexity for **heavier or split runtimes**.
