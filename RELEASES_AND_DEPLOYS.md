# Releases and deploys

Rules for every repo whose code reaches something customers or players use (or that Rome's own servers run).
Each repo's `AGENTS.md` links here; its own `AGENTS.md`/`README.md` has the exact commands.

## The rule
**Agents deploy, release or roll back only with Rome's yes for that deploy.** A yes for an earlier deploy, for merging the
pull request, or for "the task" is not a yes for this deploy. Dry runs, builds and tests are always fine.

Also, everywhere:
- Merging to `main` is not a deploy, except where the table says so. Where a merge *does* deploy, treat the merge as the deploy (Rome's yes).
- Before a deploy: note what runs now (version, image tag, digest or deployment id) so it can be rolled back, and diff against the live copy where the live copy can be newer than the repo.
- After a deploy: check it (health URL, version, a test) and say in your report what you deployed, from which commit, and how to roll it back.
- Never restart customers' game servers or change GameForge panel settings (Pterodactyl or Pelican): that is Rome's / HostMyNet's. Never touch Rome's panel user.
- Secrets stay on the hosts, in Arcane, in wrangler secrets or in ServCred, never in git or a log.
- Dependabot: patch/minor updates may merge on their own where the repo has `dependabot-automerge.yml`; that still deploys nothing. Container image updates and majors need a person.

## Who deploys what, and how

| What (users) | Repo | What triggers a deploy | Who may trigger it | Roll back |
|---|---|---|---|---|
| **Egg image** `ghcr.io/phasedexistence/sbox-server:linux` / `:wine` (every customer's s&box server on the GameForge panels) | PhasedExistence/sbox-server-egg | A release: `pwsh tools/release.ps1` (pushes a `v*` tag; CI builds, tests, pushes the customer tags). The Monday 07:17 UTC rebuild re-releases the commit customers already run. A push to `main` only makes `:edge-*`. | Rome, or an agent with Rome's yes for that release | `pwsh tools/release.ps1 -RollbackTo YYYYMMDD` (dated tags), or release an older tag again. See its `RELEASING.md` |
| **Eggs** (panel admins import them; Pelican updates from `releases/latest`) | PhasedExistence/sbox-server-egg → PhasedExistence/gameforge-sbox-egg | `pwsh tools/publish-eggs.ps1` after the image release is green | Rome, or an agent with Rome's yes | Publish the previous egg files again (each publish is a release on gameforge-sbox-egg) |
| **GitHub → Discord relay Worker** `github-discord-rich-relay` (Discord posts for our repos and s&box updates) | Dopamine-Sbox/s-box-discord-relay (`relay/`) | `npx wrangler deploy` by hand. CI only runs `--dry-run`. | Rome, or an agent with Rome's yes | `npx wrangler deployments list` before, then `npx wrangler rollback <id>`; check `GET /health` |
| **Hearth MCP** on K10 (`hearth-mcp-service`, what agents use) | Dopamine-Sbox/Hearth-MCP (`services/hearth-live`) | Build on K3, `docker save` / `docker load` on K10, then `_server-fixes/hearth-mcp/deploy-*.ps1`. Merging deploys nothing. | Rome, or an agent with Rome's yes | Keep the previous `hearth-mcp:<version>` image; redeploy it with the same script |
| **hearth-node** on K3 and **hearth-node-k10** on K10 | Dopamine-Sbox/Hearth-MCP (`services/k3-node`) | Staged copy + `docker build` + restart on the host (commands in Hearth-MCP `AGENTS.md`) | Rome, or an agent with Rome's yes | Keep the old image under its version tag (`hearth-node:<old>`) and switch back |
| **Discord bot** (Universal-Discord-Bot) on K10, Arcane project `universal-discord-bot` | Dopamine-Sbox/Universal-Discord-Bot | Build the image on K3 (K10 can't build), load it on K10, pin the new `universal-discord-bot:<date>` in the Arcane project. Database migrations (`prisma migrate deploy`) on the host only. | Rome, or an agent with Rome's yes | Pin the previous dated image again (take a DB backup before a migration) |
| **GPU pool broker** on K3 (`gpu-pool-broker`, the board, pool jobs, test-client jobs) and the worker bundle | Dopamine-Sbox/AssetFurnace-Lab (`gpu_pool/`, the live one; Dopamine-Sbox/GPU-Pool is the older copy) | Diff against the live `~/gpu-pool/app/` on K3, back it up, copy, `docker restart gpu-pool-broker`. Worker bundle: copy the `manifest.json` files to `~/gpu-pool/worker/` (workers update themselves). | Rome, or an agent with Rome's yes | Put the backed-up files back and restart |
| **Status page** (K10, Tailscale) and the other Arcane projects on K10/K3 | SacredServer/sacred-infra (`k10/<project>/`, `k3/<project>/`; status page in `k10/status-page/`) | Arcane GitOps: projects with a **deploy sync** are redeployed by Arcane when their folder changes on `main`, so **merging there is deploying**. Others only back up host changes into the repo. Check which way a folder syncs before editing it. | Merging a deploy-synced folder, or redeploying in Arcane: Rome, or an agent with Rome's yes | Revert the merge (Arcane syncs it back) or redeploy the previous compose in Arcane |
| **Our own s&box servers and test clients** on K3 (SacredServers) | PhasedExistence/sacredservers-fleet (`sbox-server/`, `sbox-testclient/`) | `deploy.sh` on K3 after all offline tests (skill k3-sbox-ops). Diff against the live copy first: it can be newer. | Rome, or an agent with Rome's yes | Back up the live files before deploying; copy them back (or the previous commit) and restart |
| **s&box server list site** on K10 (`sbox-serverlist-site`) and its collectors | SacredServer/sbox-monitor | Copy to the host and restart the compose project (repo `README.md`). Diff against the live copy first. | Rome, or an agent with Rome's yes | Back up the live files before deploying; restore them and restart |
| **Shop website** sorryehprints.com (customers of both shops) | Dopamine-Sbox/SorryEhPrints-Web | Build the image on K3, load it on K10, update the Arcane stack; Caddy on K10 proxies the domain. Firestore rules deploy separately. `STRIPE_ALLOW_LIVE_MODE` and `EMAIL_LIVE_DISPATCH_ENABLED` stay `false` until Rome says otherwise. | Rome, or an agent with Rome's yes | Previous image tag in the Arcane stack |
| **Etsy shop writes** (listings, prices, stock) | PhasedExistence/etsy-operations-processor | Any confirmed write to a live shop | Rome's confirmation **each time** | Per the tool's rollback data; otherwise fix by hand in Etsy |

New repo that deploys something? Add a row here in the same pull request that adds the deploy, and link this file from its `AGENTS.md`.

_Started 30 Dec 2026. If a row is wrong, fix it in a PR._
