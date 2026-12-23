## Summary

Describe the problem and the user-visible result of this change.

## Related issues

Link issues, discussions, upstream reports, or previous decisions. Use
`Fixes #123` when this pull request should close an issue after merge.

## Validation

List the commands, environments, games, scenes, or manual checks used to verify
the change. Include relevant results without credentials or private data.

## Risk area

- [ ] Security, credentials, or private data
- [ ] Dedicated-server hosting, graceful stop, or panel automation
- [ ] s&box engine, editor, scene, map, addon, or library behavior
- [ ] Discord, Cloudflare, public profile, or public webhook output
- [ ] Documentation or repository metadata only

## Checklist

- [ ] The change is focused and its behavior is documented.
- [ ] I ran the repository's documented validation checks.
- [ ] I added or updated tests where practical.
- [ ] I did not commit credentials, local environment files, compiled `_c`/`_d` outputs, or private data.
- [ ] New assets follow lowercase `a-z0-9_` naming rules, use Git LFS where binary, and keep hosted `.scene` paths ≤ 30 chars for dedicated server browser visibility.
- [ ] If handing off to another agent or machine, `HANDOFF.md` (or Collaborator) is updated with branch SHA, verification results, and next steps.
- [ ] Compatibility or performance claims are supported by reproducible evidence.
