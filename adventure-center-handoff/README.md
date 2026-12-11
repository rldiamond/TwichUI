# Adventure Center: handoff for Twich-Team/TwichUI

This folder holds work for **Twich-Team/TwichUI**, not for this repository. It is a feature branch,
`claude/adventure-center`: one commit (`53b2d393`) on top of `feat/group-finder` at `d09ac94b`
("Require explicit finder targets and guard shared search results").

It is parked here because the session that built it could not push to Twich-Team/TwichUI. Nothing was merged,
tagged, published to CurseForge, or sent to Plane, and Plane tickets TUI-2 to TUI-8 were left unchanged.

| File | What it is |
|---|---|
| `twichui-adventure-center.bundle` | A git bundle of `claude/adventure-center`. It needs `d09ac94b` in the receiving clone. |
| `0001-adventure-center.patch` | The same commit as an email-style patch, including the binary evidence images. |

## Put the branch into Twich-Team/TwichUI

From a clone of Twich-Team/TwichUI that has `feat/group-finder`:

```bash
git fetch /path/to/twichui-adventure-center.bundle claude/adventure-center:claude/adventure-center
```

```bash
git push -u origin claude/adventure-center
```

Then open a **draft** pull request from `claude/adventure-center` into `feat/group-finder`.
To use the patch instead: `git checkout -b claude/adventure-center origin/feat/group-finder`, then `git am 0001-adventure-center.patch`.

## Where to read

In the branch: `docs/adventure-center.md` (features, saved data, provenance, evidence, real-client check list),
`docs/adventure-center-api-audit.md` (the Forever API audit) and `docs/evidence/adventure-center/` (simulated captures).
