# Integration patterns for a shared workflow, style profiles and selection

## Align workflows to extract consensus

1. Copy out each workflow step by step (step names and outputs only). Align steps by meaning in a matrix with candidate skills as rows and stages as columns.
2. Take the intersection in each column as a shared step. Put columns unique to one source in the differences register first. Do not delete them.
3. Complete each shared step with its output, gate and provenance (which sources include it).
4. Extract broader consensus separately. Turn recurring principles across sources (writing discipline, verification practices, architectural approaches) into hard rules for the master skill.

## Dimensions for recording differences (adapt by domain, directing example)

Coverage (end to end/single stage) | Model dependency (single model/multiple models/model independent) | Verification (scripted measurement/checklist audit/visual comparison) | Interaction (ask first/default first/dual mode) | Output (prompt/plan/finished film)

## Style profile template (one section per profile)

```
## P<n> <profile name> (source <skill name>)
- Trigger: when to use it (testable conditions, no subjective impressions)
- Overrides: which shared steps change and how
- Unique mechanisms: reusable mechanisms absent from other sources
- Cost: when to avoid this profile
```

## Selecting and combining profiles

- Selection table — situation (in priority order) → primary profile → frequently borrowed modules. The agent automatically matches at intake and states the choice and reason in one sentence. The user can change it.
- Combine 1 primary profile with ≤2 borrowed modules. Borrow mechanisms only, leaving principles and aesthetics with the source.
- Resolve conflicts in descending order of precedence — standing user rules > current explicit user choice > primary profile rules > shared defaults.
- Explicitly list forbidden combinations where two profiles have mutually exclusive mechanisms, such as shot selection by auteur style versus functional formula.
- For series and sequels, reuse the previous work's primary profile and locked outputs without reselecting.

## Routing architecture

```
<master-skill>/
├── SKILL.md            # Master: shared steps, gates, selection protocol, routing table and hard rules
└── references/
    ├── workflow.md         # Detailed workflow (outputs and gates for each step)
    ├── templates.md        # Output templates by step
    ├── qc-checklist.md     # Final checklist and fix format
    ├── style-profiles.md   # Style profile registry
    └── routing-by-situation.md  # Automatic selection table
```
Keep the main file quick to load. Never put detailed profile content back into it.

## Verification

- When the host supports automatic discovery, issue two types of requests in separate fresh sessions. For the positive case, describe the domain in the user's own terms and expect the target skill to be selected. For the negative case, use an adjacent scenario outside its scope and expect no selection of that skill. Omit the skill name in both and check the host's selection or loading records. Add cases for major use scenarios.
- When explicit invocation is supported, open another fresh session and test by skill name or file path. Check whether the target loaded. Log automatic and explicit invocation separately. If the host lacks the method or selection cannot be observed, mark “Unverified” and explain why. With file access alone, check that the entry point and references are readable.
- Check saved files for valid frontmatter (both name and description), existence of every references file cited in SKILL.md, working internal relative links and compliance with the main file's soft limit (about 20KB, move excess content out before delivery).
- Use a small real task to check profile selection, necessary borrowed mechanisms and conflict resolution. Record actual evidence per the [regression benchmark set](benchmark-set.md).
- Example — director-master (2026-12-02, integrating 8 directing skills into 9 shared steps and profiles P0–P8).

Trigger records can go into the master skill's regression benchmark set, one row per request.

| Date, host and version | Skill version | Invocation | Exact request | Expected selection | Actual selection | Result and basis |
|---|---|---|---|---|---|---|
| <date, host, version> | <version or commit> | <automatic positive/automatic negative/explicit> | <original wording> | <selected/unselected> | <selected/unselected/unobservable/not run> | <passed/failed/unverified with observable record or reason for limitation> |

## Comparing variants for key disagreements only

For questions with multiple solutions, such as stage boundaries, profile grouping or selection priorities, avoid settling on the first draft.
- Present ≤3 bounded variants. For each, describe the division in one sentence, list sources covered and state the cost.
- Vary only the disputed point and share the rest. Avoid rewriting the entire document.
- Save after the user chooses. To avoid future confusion, keep no files for rejected variants. Briefly explain rejections in the delivery notes only.

## Source record in the master skill's references

| Source | Date read | Commit or version | License | Use |
|---|---|---|---|---|
| <repository or file path> | YYYY-MM-DD | <pinned commit, version or unknown> | <license or pending confirmation> | <specific ideas consulted, material quoted or adapted> |

When checking updates, look at version differences first. At publication, retain applicable copyright notices, licenses and credits for quoted and adapted content. Indicate modifications as the license requires. Where sources or licenses are temporarily unavailable, preserve the current record and deliver the verifiable parts first.

## Editing existing skills (guarded apply)

If integration requires editing a user-installed skill:
1. First back up the original files to `backup-YYYYMMDD/` inside that skill's directory and explain restoration in the delivery notes.
2. Propose a diff identifying lines and reasons. Write only after user approval.
3. Read back the files to verify that changes took effect and everything else stayed untouched.
4. By default, edit only skills created by this workflow. Treat official and external skills as read-only unless the user explicitly names them.
