# Drill 01 — Application recovery

[All drills](Scenario-Evidence) · [Recovery timeline](Incident-response-test-2026-10-25-Recovery) · [Failures and fixes](Incident-response-test-2026-10-25-Failures)

**Date:** 25 October 2026 · **Status:** Completed with manual intervention.

## Result

**Automatic application repair worked.** The agent fixed the bug, passed review and CI, merged PR #392, and deployed to development and production. Continuous user requests changed from HTTP 500 to HTTP 200.

**Monitoring needed a manual fix.** The alert then showed NoData. An owner-approved query correction restored Normal. The resolved notification was ignored without starting another incident.

**Limit:** optional enforcement was disabled. The workflow recorded `RELEASE_COMPLETED_UNVERIFIED`; formal recovery checks did not pass.

## Recovery times

All times: **25 October 2026, Brisbane (UTC+10)**; rounded to seconds.

| Measure | Start | End | Duration | Meaning |
|---|---|---|---|---|
| Agent response | 15:21:10 — alert fired | 15:27:56 — prompt received | 6m 46s | Time until the fixer received the incident. |
| Application recovery | 15:21:10 — alert fired | 15:50:03 — first HTTP 200 | **28m 53s** | Time until user requests began succeeding again. |
| Application alert clear | 15:21:10 — alert fired | 15:52:10 — alert cleared | **31m** | Time until monitoring cleared the application failure. |

**Application recovery took 28m 53s (about 29 minutes), from the firing alert to the first successful request.**

These timings describe the successful attempt, excluding earlier failed attempts. They are not an average across incidents.

## Main issues identified

- **NoData after recovery:** the error-only query returned no series when errors stopped. An approved manual query correction restored Normal.
- **Wrong repair for NoData:** PR #395 passed CI and deployed an unrelated sorting change. It did not fix monitoring.
- **Resolved alerts and cancellation:** unnecessary repairs and missing-review errors led to PR #393, which requires firing alerts and stops publication after cancellation.
- **Startup and guard failures:** invalid bot input and alert-generation changes blocked earlier attempts. Bot input was corrected; optional guards were disabled for the test.
- **Recovery verification gap:** requests recovered, but formal recovery remained unverified with enforcement disabled.

## Attempts at a glance

| Scenario | Result |
|---|---|
| [Original attempt](https://github.com/alanlima/pawlocal/actions/runs/40153656756) | Alert cleared and fired again; generation guard blocked publication. |
| [Manual replay](https://github.com/alanlima/pawlocal/actions/runs/40154604078) | Development deployed; recovery check failed. No production release. |
| [Early production attempt](https://github.com/alanlima/pawlocal/actions/runs/40158053059) | Production deployed; recovery check failed. |
| [PR #379](https://github.com/alanlima/pawlocal/pull/379) | Added the default-off enforcement toggle. |
| [Bot startup failure](https://github.com/alanlima/pawlocal/actions/runs/40162944510) | Invalid action input stopped the model from starting. |
| [Cancelled attempt](https://github.com/alanlima/pawlocal/actions/runs/40165073068) | Cancellation left no review artifact; publisher failed afterward. |
| [Application repair](https://github.com/alanlima/pawlocal/actions/runs/40165287950) | PR #392 restored successful requests. |
| [NoData attempt](https://github.com/alanlima/pawlocal/actions/runs/40167180526) | PR #395 deployed but did not fix NoData. |
| [Resolved notification](https://github.com/alanlima/pawlocal/actions/runs/40167196341) | Controller correctly skipped remediation. |
| Manual query correction | Alert became Normal; receiver ignored the next resolved notification. |
| [PR #393 checks](Incident-response-test-2026-10-25-Failures) | Post-merge description edits caused red authorization checks. Deployments were unaffected. |

The original documents and screenshots remain traceable through the [source catalogue](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/2026-10-25/catalogue.json). [Recorded measurements](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/2026-10-25/observations.json) are also available.

## Screenshots

**PR #392 merged automatically.** This shows the merge; reproduction checks were not verified with enforcement disabled.

![PR392 automatic merge](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/pr392-merged.png)

**Incident workflow completed.** Formal recovery remained unverified; the traffic and timeline provide the observed recovery evidence.

![Incident workflow completed](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/application-controller-success.png)

[Earlier failure screenshots](Incident-response-test-2026-10-25-Failures#screenshots).
