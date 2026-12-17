# Trial record template (based on the deep-skill-finder review format)

Create a record for every candidate skill trial and for the first real task a master skill handles. Append by date in the task's working directory or the user-maintained master skill.

```
## Trial record YYYY-MM-DD
- Subject: <skill / master skill name> (pinned source: <repo>@<commit> or local path)
- Scenario: <one sentence describing the real task and constraints>
- Execution: <did it work, steps completed, verification passed (live trigger test/output check/user acceptance), blockers and exceptions>
- User feedback: <key points in the user's words, approval/rejection and reasons>
- Risks and costs: <dead interfaces, extra dependencies, paid features, token/time costs, capability limits — write “None observed” if absent>
- Conclusion: <one sentence for future screening describing when it is reliable or unreliable>
```

When searching or integrating again in the same domain, read past trial records before ranking recommendations. Give the greatest weight to similar scenarios (see reranking by practical evidence in search-and-screen.md).
