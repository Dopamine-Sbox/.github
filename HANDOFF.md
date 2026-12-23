# Multi-Agent Handoff Packet (`HANDOFF.md`)

Copy this packet into a repository's `HANDOFF.md`, PR description, or `sbox-collaborator` handoff note whenever transferring work between machines or agents.

```markdown
## Handoff — YYYY-MM-DD HH:MM (TZ)

- **From (Machine / Agent):** CoreDestruction / Thread-Observer / <name>
- **Repository & Branch:** `Dopamine-Sbox/<repo>` @ `<branch>` (`<short-sha>`)
- **Active File Reservations:** `<paths currently owned or edited>`

### What Changed
- Concise bullet list of concrete changes (file paths + behavior).

### Verification Evidence (Commands Run)
- `dotnet build ...` → `0 Error(s), 0 Warning(s)`
- `dotnet test ...` → `X/X passed`
- `python Development/Scripts/check_asset_names.py` → `0 errors`
- Visual / Editor check (if applicable) → `<screenshot or scene verified>`

### Untouched / Excluded Scope
- Any files intentionally left uncommitted, excluded, or belonging to another repo/branch.

### Known Risks / Blockers
- Open questions, external credentials needed, or failing upstream checks.

### Exact Next Step
1. Clear, actionable first step for the next agent or human.
```
