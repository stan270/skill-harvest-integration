# Project fit gates (v0)

## Inventory, verification and deduplication

First record the target project's needs, existing capabilities, technology stack, rules and hard constraints. Support each with project files or user requirements. For each candidate category, check the original source, content and available integration entry points. Merge duplicates by canonical source plus candidate identifier. Record the verification date and verifiable version. Check previous exclusions under the [prior exclusion rules](search-and-screen.md#prior-exclusions).

## General project fit gates

Score each item 0 or 1 per the table and attach evidence links or file paths. For missing evidence, record “0 · Unverified” and list outstanding checks. Scores summarize evidence of fit. Hard constraints and safety vetoes take precedence.

| Gate | Dimension | 1 point | 0 points |
| --- | --- | --- | --- |
| 1 · Static | **Needs** | Identify at least one confirmed project gap and affected workflow step, with evidence the candidate fills it. | No specific need, existing coverage or insufficient evidence of capability. |
| 1 · Static | **Stack and standing rules** | Check the target stack, interfaces and established rules individually. All hard constraints are met. | At least one hard constraint conflicts or remains unverified. List evidence of conflicts or pending checks. |
| 1 · Static | **Integration cost** | List steps or files to change, dependencies, labor hours and rollback costs. All fit this round's budget and resource constraints. | Confirmed overrun or required changes or costs still awaiting estimates. |
| 2 · Structure | **Maintenance baseline** | Interfaces, usage and limits are verifiable. The project has clear maintenance ownership, update and exit paths that meet its established minimums. | Any missing item or conflict with maintenance requirements. |
| 2 · Safety | **Safety baseline** | Applicable read-only safety checks are complete, data flows and permissions meet project constraints, and no findings require a decision or veto. | Checks incomplete or findings require a decision or veto. |

- **Gate 1.** Exclude confirmed violations of project hard constraints and record the specific clauses. Seek evidence for unverified constraints. Stay at static verification until it is available.
- **Gate 2.** Use the [static safety checks](search-and-screen.md#static-safety-checks) to inspect execution entry points, record evidence and address findings. Downgrade structural or maintenance failures to reference only. Exclude clear violations of the project's maintenance baseline.
- **Gate 3.** Evidence from similar projects and small trial runs affect recommendation order only. Record failed or unattempted trial installations. Base usability and integration status on actual evidence.

## Pilot category example for open-source tools

Check the official source repository's README, actual source code and at least one of its build manifests, executable entry points or official release artifacts. Deduplicate by canonical source repository URL plus tool subpath. Check each tool in collections separately, merge mirrors and separate independently maintained forks with distinct artifacts. Keep indexes and tutorials as leads. Pin a commit SHA or release version corresponding to the source. Use stars and recent updates only to help prioritize reading.

| Example evidence | How to assess it for the project |
| --- | --- |
| **License** | Check the original license at the pinned version. Record SPDX identifier or original name, type and obligations for commercial use, modification, distribution or hosting. Veto if no applicable license exists or the intended use is explicitly prohibited. Keep only source links for reference where permission is unclear. |
| **Deployment cost** | Check Docker or native installation paths, required runtimes and services, CPU, memory, disk and paid dependencies individually against the target environment and budget. Veto if the core case requires a paid API and no local or free route can complete the same case. |
| **Maintenance activity** | Record the latest substantive default branch commit and release date. Take up to 3 newest non-bot issues from the last 90 days that are at least 30 days old. Record time to the first meaningful maintainer response. Mark evidence of activity if the latest commit is at most 180 days old and at least one issue received a response within 30 days. Mark unverified without public samples. Veto if the repository is archived or if substantive commits and official releases (if any) are all over 365 days old, provided checks of official announcements and forks find no actively maintained successor or compatible fork. |
| **Documentation, overlap and safety** | Check completeness in four areas — installation, configuration, minimal case with expectations, and troubleshooting. Compare individually with the project's current tools and versions. Inspect actual installation and runtime entry points, dependencies and containers read-only. Relevant OpenSSF Scorecard results may supplement evidence. Record version coverage and date. |
