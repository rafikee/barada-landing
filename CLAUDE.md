# barada-landing

The landing page at **https://barada.dev**. One `index.html` served by `nginx:alpine`. Runs
on the baradapi Pi (`ssh baradapi`) through Coolify.

## Deploying

**`git push` to `master` is the deploy.** The default branch here is `master`, not `main`.
GitHub Actions builds a `linux/arm64` image on a native arm runner, pushes it to
`ghcr.io/rafikee/barada-landing:latest`, and calls the Coolify API, which pulls the image on
the Pi and restarts the container. Moved off Pi-side source builds on 2026-12-01.

```bash
~/.claude/skills/newapp/scripts/watch-deploy.sh barada-landing     # follow the build + deploy
~/.claude/skills/newapp/scripts/verify-app.sh barada-landing la1t6ognf2yh5kyjltfn9yot 8888 barada.dev
gh workflow run build-and-deploy -R rafikee/barada-landing         # deploy with no code change
```

Run `verify-app.sh` from inside this repo, and pass `barada.dev` as the fourth argument or
it checks `barada-landing.barada.dev`, which does not exist. A 200 from the URL proves
nothing on a redeploy, because the container being replaced answers 200 too. The digest
checks are what count.

**Never `docker build` on the Pi, and never deploy by hand.** Source builds peg the Pi's
load past 20 and drop SSH.

## This app's values

| | |
|---|---|
| Public URL | `https://barada.dev` |
| Image | `ghcr.io/rafikee/barada-landing:latest` (public) |
| Coolify app UUID | `la1t6ognf2yh5kyjltfn9yot` (named `barada-landing-ghcr`, project "Barada Landing Page") |
| Ports | host `8888` → container **`80`** |
| Coolify domain | `https://barada.dev`, a real custom domain and not an sslip.io URL |
| Health check | on, `GET /` expecting 200 |
| Server | `baradapi` (Pi 5) |

The old source-build app `b85nyfbvwxtk4phs7xllfrs9` (named `barada-landing`) is stopped and
kept for rollback. It still has `https://barada.dev` on it as well, which is why the new
app's domain had to be set with `force_domain_override=true`. If a container named with the
old UUID is ever running, something re-triggered the old app, and it will be fighting this
one for host port 8888.

## When a deploy doesn't take

```bash
cd ~/dev/barada-landing && ~/.claude/skills/newapp/scripts/verify-app.sh barada-landing la1t6ognf2yh5kyjltfn9yot 8888 barada.dev
```

Eight checks from the image outward; the first failure names the layer. A 502 with a
healthy container means the host port isn't bound or the tunnel ingress is wrong. The
tunnel sends `barada.dev` straight to host port 8888, so the mapping has to stay `8888:80`.

Full pipeline docs: `~/dev/baradapi-ghcr-runbook.md` (how this app was migrated, with the
gotcha catalogue). Changing the port or hostname touches three places: Coolify
`ports_mappings`, `/etc/cloudflared/config.yml` on the Pi, and the Cloudflare DNS record.
