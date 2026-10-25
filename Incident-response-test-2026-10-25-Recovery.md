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

**Application recovery took 28m 53s (about 29 minutes), from the firing alert to the first successful request.**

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

**Application recovery: 28m 53s (about 29 minutes)** — 28m 53s to the first HTTP 200; 31m to alert clear. This measures the successful attempt, excluding earlier failed attempts. Times are rounded to the nearest second. The same user traffic generator recorded 812 failures followed by 217 successful requests, observed for about eight minutes.

Proof: [CI](https://github.com/alanlima/pawlocal/actions/runs/40165940090) · [Development](https://github.com/alanlima/pawlocal/actions/runs/40166007396) · [Production](https://github.com/alanlima/pawlocal/actions/runs/40166598515) · [Merge screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/pr392-merged.png) · [Workflow screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/application-controller-success.png)

[View the drill screenshots](Incident-response-test-2026-10-25#screenshots).

## Main callouts

NoData after application recovery required an owner-approved manual query fix; PR #395 did not address it. PR #393 fixed resolved-alert admission and publication after cancellation. Formal recovery remained unverified with enforcement disabled. [All issues](Incident-response-test-2026-10-25#main-issues-identified).
