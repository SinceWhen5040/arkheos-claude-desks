---
name: verify-desk
description: Check a generated private Desk against the reviewed method and test whether a saved Claude plugin responds correctly to fresh evidence. Use for installation checks and regressions.
---
# Verify the Desk

Report each stage with what was observed. Say which stages were untested.

1. **Files.** Inspect the actual package root, JSON manifest, skill paths, matching frontmatter, references, approved boundaries, display defaults and usage rules. Inspect every new skill. Confirm no credentials or source records are embedded. Compare updates against the actual old source for preserved modules. Correct packaging errors within the authorized build.
2. **Save.** Look for the host's saved plugin identity and version, and verify the installed skills where accessible. Distinguish created files, a visible save control, user-reported save and confirmed installation. Never request another save on an ambiguous result.
3. **Use.** If the installed Desk is available, run a harmless fictional check through it alone. Ask a different question, change one input, then retry without that input. Verify only supported findings change and stale values disappear. Do not access real services or send anything. A simulated transcript cannot prove installed behavior.
4. **Preferences.** Test a one-time view. For an explicitly requested persistent change verify the same layout identity and new revision. Reopen with different synthetic inputs and check retained order and absence of prior answers. Report actual rendering separately from data returned by a tool.

Use [the fictional print shop](../../references/print-shop.md) for an end-to-end pilot. If blocked, identify the first missing capability and resume only unfinished checks later.
