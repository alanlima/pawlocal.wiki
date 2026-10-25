# Drill 01 — Application recovery

[All drills](Scenario-Evidence) · [Recovery timeline](Incident-response-test-2026-10-25-Recovery) · [Failures and fixes](Incident-response-test-2026-10-25-Failures)

**Date:** 25 October 2026 · **Status:** Completed with manual intervention.

## Result

**Automatic application repair worked.** The agent fixed the bug, passed review and CI, merged PR #392, and deployed to development and production. Continuous user requests changed from HTTP 500 to HTTP 200.

**Monitoring needed a manual fix.** The alert then showed NoData. An owner-approved query correction restored Normal. The resolved notification was ignored without starting another incident.

**Limit:** optional enforcement was disabled. The workflow recorded `RELEASE_COMPLETED_UNVERIFIED`; formal recovery checks did not pass.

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
