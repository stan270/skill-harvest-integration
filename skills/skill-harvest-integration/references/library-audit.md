# Quarterly library audit (inspired by skillreaper / groundskeeper)

Prevent installed skills from competing for triggers and remove stale index entries. Propose changes only, prefer reversible actions and act only on the user's explicit request.

## Audit steps

1. **Inventory.** Prefer the environment's installed skill list. If unavailable, read the workspace and user-specified or configured skill directories. Record names, paths, purposes and audit scope.
2. **Classify usage.** Use memory and recent task records to mark frequent, occasional or long dormant skills. Mark missing records “No evidence.” Never invent usage counts.
3. **Check overlap.** Group skills with highly similar descriptions or overlapping indexes in the same domain. Recommend which to keep and explain why.
4. **Propose actions.** List three actions separately — keep, merge (incorporate content into the master skill or index and back up originals), and disable (remove from trigger discovery while retaining files in place or in an archive directory).
5. **Execute.** Stay within authorized scope. Prefer the environment's disable function or move skills outside its discovery scope. Preserve a recovery path. Recheck the list or trigger results.
6. **Record.** Log date, scope, inventory and outcomes in the user-designated project for future comparison.

## Hard limits

- Mark built-in or deployment-managed skills as system items. Follow the permissions and management methods supported by the environment.
- Apparent overlap in index skills often reflects intentional layering. Read the skills themselves before proposing a merge.
- Missing usage records do not imply lack of value. Mark rare but critical skills (such as incident handling) “Keep for occasional use” and exclude them from disablement.
