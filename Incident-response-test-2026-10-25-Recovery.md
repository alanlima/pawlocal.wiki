# Recovery timeline

[Test summary](Incident-response-test-2026-10-25) · [Failures and fixes](Incident-response-test-2026-10-25-Failures)

All times: **25 October 2026, Brisbane (UTC+10)**.

## Application repair — automatic

[Run 40165287950](https://github.com/alanlima/pawlocal/actions/runs/40165287950) fixed rating sorting through [PR #392](https://github.com/alanlima/pawlocal/pull/392).

| Time | Event |
|---|---|
| 15:21:10 | Alert started firing. |
| 15:27:56 | Fixer received the prompt. |
| 15:32:40 | Independent model review passed. |
| 15:34:05 | PR merged automatically after CI. |
| 15:43:44 | Development release completed. |
| 15:50:03 | First successful user request. |
| 15:52:10 | Application alert cleared. |
| 15:52:35 | Production release completed. |

**Recovery took about 29 minutes to the first HTTP 200.** The same user traffic generator recorded 812 failures followed by 217 successful requests, observed for about eight minutes.

Proof: [CI](https://github.com/alanlima/pawlocal/actions/runs/40165940090) · [Development](https://github.com/alanlima/pawlocal/actions/runs/40166007396) · [Production](https://github.com/alanlima/pawlocal/actions/runs/40166598515) · [Merge screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/pr392-merged.png) · [Workflow screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/application-controller-success.png)

## Alert correction — manual, owner approved

The error-only query returned NoData after requests recovered. Query A was corrected to return zero when traffic exists without errors, while keeping NoData when telemetry is missing.

| Time | Event |
|---|---|
| 17:16:03 | Corrected query saved. |
| 17:16:14 | Alert became Normal. |
| 17:17:49 | Resolved notification arrived and was ignored. |
| 17:20:31 | Observation ended; no new incident run. |

The final traffic sample contained **180 requests, all HTTP 200**.

**Remaining gap:** NoData required manual intervention. With enforcement disabled, formal recovery verification remained unverified. Passing CI and a green workflow do not replace that verification.
