# Project integration package template (v0)

- **Target project and baseline** <project path, baseline version, current workflow and relevant directories>
- **Unmet needs and constraints** <specific gaps and acceptance criteria, existing capabilities, stack and standing rules, with evidence>
- **Verification time** <date, time, time zone>

## Integration list

For each item, specify the actual workflow step and repository directory or file in the target project, plus the candidate's pinned version and source. Mark unpinned candidates “Pending confirmation.” Record actual implementation status as integrated or pending integration.

| Project need | Project workflow step and directory/file | Candidate and pin | Integration changes and tradeoffs | Project acceptance and rollback | Implementation status |
| --- | --- | --- | --- | --- | --- |
| <need and project evidence> | <workflow step, repository-relative path> | <source link, commit SHA, release version and artifact digest, or content digest for unversioned materials> | <how to integrate, which differences to keep or discard and why> | <invocation or input, expected result, actual evidence or pending checks, version to restore and method> | <integrated/pending integration> |

## Candidates and fit evidence

| Candidate and source | Check time and version | Difference in one sentence | Project fit gate evidence | Decision for this project and reasons |
| --- | --- | --- | --- | --- |
| <item and link> | <time, version or pending confirmation> | <gap filled relative to current approach> | <evidence, conflicts and gaps per item> | <integrate/awaiting trial integration/reference only/decline and why> |

## Open-source tool pilot record

Look up stars, forks and update time during the task. State the time field's meaning, source link and query time. Check the original License at the pin. Retain unavailable fields with reasons.

| Tool and version | Stars/forks/update time/License | Sandbox trial status | Environment, case and actual evidence | Measured usage, blockers and cleanup |
| --- | --- | --- | --- | --- |
| <project tool and pin> | <observed values and links> | <verified usable/trial installation failed/static verification> | <environment, command, input, expectation and output or reason untested> | <elapsed time, CPU, memory, disk, dependencies, blockers and cleanup results> |

Sandbox results cover only the stated version, environment and case. Enter in-project acceptance results in the integration list.

## Exclusions and discovery log

| Project/source | Check time and version | Stopping point | Criterion and evidence |
| --- | --- | --- | --- |
| <candidate or lead> | <time, version or pending confirmation> | <verification/gate 1 static/gate 2 structure or safety> | <applicable exclusion or reference-only clause and evidence link> |

Record failed or unattempted trial installations in the pilot record and integration decisions.

| Channel | Query | Hits | New after deduplication |
| --- | --- | --- | --- |
| <channel name> | <actual query or reason skipped> | <count or not run> | <count or not run> |

- **Stopping rationale and coverage** <channels checked, unchecked scope and reason for stopping>
