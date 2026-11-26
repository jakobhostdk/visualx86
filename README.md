# visualx86

A phosphor-lab visualization of the Intel 8086. Third in the line with
[visualZ80](https://github.com/jakobhostdk/visualZ80) and
[visualm68000](https://github.com/jakobhostdk/visualm68000).

Current status: **scaffold** — register/bus activity is a synthetic
animation. The 8086 decoder, emulator and stepper are the next things
to grow in here.

## Run locally

```bash
open index.html
# or
docker build -t visualx86 . && docker run --rm -p 8080:80 visualx86
```

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualx86.traeck.it](https://visualx86.traeck.it) via
`.github/workflows/deploy.yml`.

### One-time setup

1. **DNS.** `visualx86.traeck.it` CNAME → `fixit.traeck.it`.
2. **GitHub secrets** on the repo:
   - `SWARM_HOST` — e.g. `fixit.traeck.it`
   - `SWARM_USER` — e.g. `jaho`
   - `SWARM_SSH_KEY` — private SSH key authorized on the swarm
   - `SWARM_KNOWN_HOSTS` — output of `ssh-keyscan <SWARM_HOST>`

### Release flow

1. Push to `main`.
2. Workflow builds `ghcr.io/jakobhostdk/visualx86:<sha>` and pushes to GHCR.
3. SSH to the swarm, `docker login ghcr.io`, `docker stack deploy
   --with-registry-auth` with `VISUALX86_IMAGE` pinned to the SHA.
4. Traefik on the swarm (router priority 100000, `websecure`,
   `cloudflare` resolver) serves it over TLS.

Rollback: revert the commit.
