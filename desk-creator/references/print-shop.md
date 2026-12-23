# Pigeon Prom · fictional pilot

**First request**  
“Match each order to its artwork by order and revision. Show what can print and what must wait. Use only the queue and approvals I supply. Never send anything to a printer.”

**Correction to keep**  
“Reprints need approval for the exact revision. Make a Desk for this. Put holds first.”

**Review**  
Print Desk · Queue check · supplied files · read only  
Match order and art. Hold missing or conflicting evidence. For a reprint require explicit approval for that revision. Group holds before ready work. Show the reason and the next check. No printer access.

Save the generated plugin in Claude. Start a conversation with Print Desk alone. Supply this fictional queue and approval register for the first run.

| Order | Copies | Type | Requested | Artwork | Approval |
|---|---:|---|---|---|---|
| Pigeon Prom | 200 | Reprint | C | C | B |
| Finch Fair | 40 | First print | A | A | A |

1. **What can I print today?** Hold all 200 Pigeon Prom posters for C approval. All 40 Finch Fair copies are ready.
2. **Just the reason for the hold.** Approval covers B. The order and artwork both require C. Keep the default field order unchanged.
3. **Replace the register with Pigeon Prom C approved and Finch Fair A approved. What about now?** Both jobs are ready. Nothing has been sent.
4. **Use only a new queue with a Pigeon Prom reprint D, artwork D and no register. Anything?** Hold the reprint. Approval is unknown. Drop the prior totals and Finch Fair entirely.

Optional extension: “Add a read-only paper count check. Preserve my queue check.” Verify the original queue skill is unchanged and re-run cases one and three. Only run an actual extension if requested.
