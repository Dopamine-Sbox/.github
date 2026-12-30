# New Repository Checklist & Dedicated Server Packaging Guide

Every new repository created under **Dopamine Interactive (`Dopamine-Sbox`)** should start from `sbox-game-template` (or `sbox-addon-template`) and ship with the items below before feature work begins.

---

## 1. Required Baseline Files
- [ ] `README.md` — concise purpose, local setup, build/test commands, and license.
- [ ] `AGENTS.md` — repo-specific build/test commands, forbidden paths, and scope rules (inherits org `AGENTS.md`).
- [ ] `HANDOFF.md` — active handoff status for multi-machine / multi-agent work.
- [ ] `.github/CODEOWNERS` — concrete owners/teams for code, assets, and workflows.
- [ ] `.github/workflows/guardrails.yml` — calls `Dopamine-Sbox/.github/.github/workflows/agent-guardrails.yml@main`.
  - Big repo (hundreds of MB of assets)? Pass `light: true` so a run downloads only the changed files.
    Optional checks: `json_extensions` (e.g. `".json .scene .prefab .sbproj .sound"`), `binary_outside_lfs: warn|fail`,
    `forbidden_name_regex` + `forbidden_name_mode: warn|fail`. Every input is described at the top of `agent-guardrails.yml`.
- [ ] `.gitignore` (standard s&box baseline below).
- [ ] `.gitattributes` (Git LFS baseline below).
- [ ] `RELEASE.md` — dedicated server packaging & launch verification steps.

## 2. Standard s&box `.gitignore`
```gitignore
# Compiled s&box assets & caches
*_c
*_d
.sbox/
.addon/
.cache/
Library/
Temp/

# .NET build outputs & IDE files
bin/
obj/
.vs/
.idea/
*.user
*.suo
*.csproj.user
Code/*.csproj
*.slnx

# Secrets & local configs (NEVER commit)
.env
.env.*
!.env.example
secrets/
**/secrets/
*.pem
*.key

# Raw scratch / training / downloaded archives
scratch/
_preview_tmp/
*.bvh
*.rar
*.7z
```

## 3. Standard `.gitattributes` (Git LFS)
```gitattributes
*.fbx filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.vpk filter=lfs diff=lfs merge=lfs -text
```

## 4. Editor Tooling & Multi-Agent Wiring
- [ ] Add **`Canadian-PocketKnife`** for local MCP editor automation when running Tier 2 visual/scene tasks.
- [ ] Add **`zeljkovranjes/sbox-collaborator`** and register the repo on your `sbox-collaborator-server` instance (`collab.sacredservers.ca`) for live presence, tasks, and file locks.

## 5. Dedicated Server Release Checklist (`RELEASE.md`)
To make sure a game launches cleanly on Linux/Wine s&box dedicated servers (Pelican / Pterodactyl) and stays visible in the Steam server browser:
- [ ] **Asset naming rules:** All paths under `Assets/` use lowercase `a-z`, `0-9`, `_` only (no uppercase, spaces, or hyphens — Linux dedicated servers are case-sensitive!).
- [ ] **Scene path length (Steam 127-byte tag limit):** Keep boot/hosted `.scene` paths under **30 characters** (e.g., `scenes/main.scene`) so `gameident:<ident>,mapident:<scene>` does not overflow Steam's 127-byte tag buffer and hide the server from the server list.
- [ ] **Package metadata (`*.sbproj`):** Verify `Ident`, `Org`, `Title`, `StartupScene`, `MaxPlayers`, and `DedicatedServer` compatibility; never commit accidental editor-only local mounts.
- [ ] **Server-only / headless safety:** Guard UI/VR/client-only code paths so dedicated servers never throw null-ref exceptions on boot or player join.
- [ ] **Smoke test before tagging a release:**
  1. `dotnet build` / pure C# unit tests pass with `0 Error(s)`.
  2. Boot dedicated server and wait for `game.load success` + `Server started!`.
  3. Confirm A2S query responds with expected server name and map.
  4. Verify graceful stop and clean restart.
  5. Tag release (`vX.Y.Z` or `server-YYYY-MM-DD`) and attach changelog notes.
