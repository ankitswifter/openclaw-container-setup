# Remote machine and networking

“Remote” here means **not the same OS process as the gateway**—often a **cloud VM**, **second physical machine**, or **separate Docker host**.

## Topology options

### A. Everything on one Docker host (simplest)

Gateway + optional node host + shared volumes. Browser hits `http://127.0.0.1:18789`. No public ports required.

### B. Gateway local, builds on a remote VM

- Gateway and Control UI stay on your laptop or a small server.
- A **remote machine** holds large clones, compilers, and Docker. Agents reach it via:
  - **SSH** tools configured in OpenClaw, or
  - **Another node host** running on that machine’s Docker, pointing back to the gateway over a **VPN or SSH tunnel**.

Prefer **least exposure**: if the gateway has a public IP, put it behind auth, TLS termination, and allowlists.

### C. Gateway on a server, you tunnel for admin

- Run the gateway on a VM with Docker.
- Do **not** open `18789` to `0.0.0.0/0` unless you understand the risk.
- Use **SSH local forwarding** for occasional UI access:

  ```bash
  ssh -N -L 18789:127.0.0.1:18789 user@your-server
  ```

Then browse `http://127.0.0.1:18789` on your laptop.

## Firewalls and DNS

- **Between node host and gateway:** allow the node container to resolve and reach `openclaw-gateway:18789` on the Compose network (default allow).
- **Between remote VM and gateway:** allow outbound from VM to gateway host:port, or tunnel.
- **Ingress for webhooks** (if you add your own HTTP services): separate concern; use a secret header or mTLS, and never put provider API keys in ticket bodies.

## Workspace consistency

Remote setups fail when **paths disagree**: the agent thinks the repo is `/home/node/.openclaw/workspace/foo` but your build scripts use `/workspace/foo`. Pick **one canonical mount** and document it for every container and SSH session.

## Operational checklist

1. **Secrets:** gateway token, model keys, and git credentials are rotated independently.
2. **Disk:** workspace and Docker layers grow quickly; snapshot VMs for demos.
3. **Cost:** remote GPUs or large CI machines should have budget alerts tied to model provider usage.
4. **Updates:** pin `OPENCLAW_IMAGE` digests or tags; test upgrades on a clone of your config volume.

For a disposable build host (git identity, branch strategy, verification commands), reuse the same ideas as any automation sandbox: **least privilege**, **expendable credentials**, **no production data**.
