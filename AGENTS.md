# Dopamine Interactive — Organization Agent Contract (`AGENTS.md`)

Applies to every AI coding agent (Claude Code, Codex, Cursor, Antigravity, Copilot) and human contributor working in `Dopamine-Sbox` repositories.

## 1. Branching, PRs & Ownership
- **One agent per branch:** Never let two agents push to the same branch simultaneously.
- **PRs into `main`:** Land cross-system features, shared libraries, and multi-agent work via Pull Request into `main` so CI guardrails and review checks run first.
- **No silent pushes or destructive ops:** Never push, force-push, delete branches/repos, or deploy to live infrastructure without explicit human confirmation.
- **Keep commits clean:** Plain, honest messages. Agent-made commits end with the `Co-Authored-By:` and `Claude-Session:` trailers so it stays clear which changes an agent made and how (Rome, 30 Dec 2026).

## 2. Two-Tier s&box Workflow (Cut Heavy Editor Overhead)
1. **Tier 1 — Headless First (90% of work, ~0 GPU):**
   - Author pure C# logic & standalone `dotnet test` / `dotnet run` verification harnesses outside the GUI Editor.
   - Run headless Blender / Python / TexForge asset, rigging, and `.anim`/`.fbx` pipelines with automated QA checks and contact-sheet previews.
   - Run `check_asset_names.py` and local s&box CLI asset compile checks before opening the Editor.
2. **Tier 2 — Live s&box Editor (final 10%):**
   - Use **`Canadian-PocketKnife`** (editor MCP tools) for scene assembly, final `.vmdl`/`.vmat`/`.anim` compile verification, and playtest screenshots.
   - Use **`sbox-collaborator`** (`zeljkovranjes/sbox-collaborator`) to reserve files you are editing, announce API changes, and check who else is active before editing shared code.

## 3. Hard Guardrails & Secret Hygiene
- **Never commit or print secrets:** `.env`, `secrets/`, API keys, Discord/Trello/GitHub tokens, cookies, panel URLs, private IPs, or personal identifiers.
- **Never commit compiled/temp artifacts:** `_c`, `_d`, `bin/`, `obj/`, `.vs/`, `.sbox/`, raw downloaded mocap/training archives.
- **Use Git LFS for binary media:** `.fbx`, `.png`, `.mp4`, `.wav`, `.blend`, `.psd`, `.glb`.
- **Two-strike loop stop:** If a build, test, or fix fails twice in a row with the same error, stop, summarize the root cause, and hand off to a human rather than looping blindly.

## 4. Mandatory Handoffs
- Before ending a session or handing work to another machine/agent (`CoreDestruction` ↔ `Thread-Observer` ↔ teammates), update `HANDOFF.md` (or post a Collaborator handoff) with:
  1. Branch & commit SHA
  2. Exact verification commands run and their real results
  3. Any uncommitted local files or blockers
  4. The exact next step

## 5. Releases & Deploys
- **Agents deploy, release or roll back only with Rome's yes for that deploy** (a yes for merging or for an earlier deploy is not one).
- Per repo: what triggers a deploy, who may trigger it, how to roll back: [RELEASES_AND_DEPLOYS.md](RELEASES_AND_DEPLOYS.md). A repo that starts deploying something adds its row there.
