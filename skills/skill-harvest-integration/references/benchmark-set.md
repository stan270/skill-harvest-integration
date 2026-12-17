# Fixed regression benchmark set (inspired by SkillsBench)

Trial records capture individual cases. Run the same benchmark tasks on every revision of a master skill to catch improvements to A that break B.

## Build the set when creating the master skill and save it in references/benchmark-set.md

- Start with 3–5 tasks covering common branches and those prone to selection errors. At least one minimal case must produce the skill's promised main deliverable through the core workflow. Branches can share parameterized cases. Expand the set for complex skills as needed.
- Fix four things per task — input (the user's words or equivalent), expected behavior (mode, steps and output), pass criteria (3–5 checkable items) and last result.
- Keep tasks small enough for one conversation round and independent of live external state. Exclude prices and news.

## Rerun after revisions and before delivery

1. Run each task with the current version and compare actual outputs against the pass criteria.
2. Record the date, skill version, runtime environment, result and evidence in the benchmark table. Use “Passed in execution” for actual runs meeting the criteria and “Failed in execution” for errors or unmet criteria. Use “Walkthrough only” for a workflow review and state its scope. For “Not run,” name the missing host, media tool or other reason. Neither walkthroughs nor unexecuted cases count as passes.
3. Retain the latest passing run and its evidence. If a case previously passed under comparable conditions and now fails in execution, record a regression and fix it or disclose it to the user before delivery. Record a failure on the first run as a baseline failure.
4. If obsolete tasks require changes to the set itself, explain them separately and retain the original cases' verification records.

## State verification coverage at delivery

Write “Core workflow tested in practice” only after at least one core case passes in execution. For partial runs, specify verified steps or cases and blockers. Static checks or walkthroughs alone allow delivery labeled “Static verification only” or “Walkthrough only.” List actual passes, total cases, unverified scope and reasons. Record [trigger verification](integration-patterns.md#verification) separately.
