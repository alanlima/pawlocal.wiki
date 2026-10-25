# Recovery timeline

[Test summary](Incident-response-test-2026-10-25) · [Failures and fixes](Incident-response-test-2026-10-25-Failures)

All times: **25 October 2026, Brisbane (UTC+10)**.

## What the durations mean

All times: **25 October 2026, Brisbane (UTC+10)**; rounded to seconds.

| Measure | Start | End | Duration | Meaning |
|---|---|---|---|---|
| Agent response | 15:21:10 — alert fired | 15:27:56 — prompt received | 6m 46s | Time until the fixer received the incident. |
| Application recovery | 15:21:10 — alert fired | 15:50:03 — first HTTP 200 | **28m 53s** | Time until user requests began succeeding again. |
| Application alert clear | 15:21:10 — alert fired | 15:52:10 — alert cleared | **31m** | Time until monitoring cleared the application failure. |
| NoData resolution | 15:53:10 — NoData began | 17:16:14 — Normal observed | 1h 23m 04s | Elapsed time to resolve a separate monitoring-query issue, including investigation and manual correction. |
| Query correction taking effect | 17:16:03 — query saved | 17:16:14 — Normal observed | 11s | Time from saving the approved query to seeing Normal. |

**Application recovery was about 30 minutes.** The later NoData period was a monitoring issue after requests had recovered.

The previous “alert to final Normal” figure (15:21:10 → 17:16:14 = 1h 55m 04s) combined both issues. It was elapsed time to the final monitoring state, **not application downtime or time spent editing the query**.

## Application repair — automatic

[Run 40165287950](https://github.com/alanlima/pawlocal/actions/runs/40165287950) fixed rating sorting through [PR #392](https://github.com/alanlima/pawlocal/pull/392).

| Time | Since alert | Event |
|---|---|---|
| 15:21:10 | 0m | Alert started firing. |
| 15:27:56 | 6m 46s | Fixer received the prompt. |
| 15:32:40 | 11m 30s | Independent model review passed. |
| 15:34:05 | 12m 55s | PR merged automatically after CI. |
| 15:43:44 | 22m 34s | Development release completed. |
| 15:50:03 | **28m 53s** | **First successful user request.** |
| 15:52:10 | **31m** | **Application alert cleared.** |
| 15:52:35 | 31m 25s | Production release completed. |

**Application recovery: about 30 minutes** — 28m 53s to the first HTTP 200; 31m to alert clear. This measures the successful attempt, excluding earlier failed attempts. Times are rounded to the nearest second. The same user traffic generator recorded 812 failures followed by 217 successful requests, observed for about eight minutes.

Proof: [CI](https://github.com/alanlima/pawlocal/actions/runs/40165940090) · [Development](https://github.com/alanlima/pawlocal/actions/runs/40166007396) · [Production](https://github.com/alanlima/pawlocal/actions/runs/40166598515) · [Merge screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/pr392-merged.png) · [Workflow screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/application-controller-success.png)

## Alert correction — manual, owner approved

The error-only query returned NoData after requests recovered. Query A was corrected to return zero when traffic exists without errors, while keeping NoData when telemetry is missing.

| Time | Event |
|---|---|
| 15:53:10 | NoData began after application recovery. |
| 17:16:03 | Corrected query saved after investigation and owner approval. |
| 17:16:14 | Normal observed: **1h 23m 04s after NoData began; 11s after the query save.** |
| 17:17:49 | Resolved notification arrived and was ignored. |
| 17:20:31 | Observation ended; no new incident run. |

The final traffic sample contained **180 requests, all HTTP 200**.

**Main callouts:** NoData needed a manual query fix; PR #395 did not address it. PR #393 fixed resolved-alert admission and publication after cancellation. Formal recovery remained unverified with enforcement disabled. [All issues](Incident-response-test-2026-10-25#main-issues-identified).
