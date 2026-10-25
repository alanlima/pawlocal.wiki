# Application recovery and monitoring correction

[Campaign index](Incident-response-test-2026-10-25) · [Failure scenarios](Incident-response-test-2026-10-25-Failures)

## E07 — genuine application repair

**Expected:** a firing application failure produces a reviewed repair, passes real candidate CI, merges automatically, deploys the same release through DEV and PROD, and restores the user journey under continuing traffic.

**Observed:** [controller 40165287950](https://github.com/alanlima/pawlocal/actions/runs/40165287950), [issue #390](https://github.com/alanlima/pawlocal/issues/390) and [PR #392](https://github.com/alanlima/pawlocal/pull/392) completed that operational chain. The repair made rating sorting null-safe. The user's existing traffic generator remained running; no agent traffic restart or application probe caused the recovery.

| Milestone | Brisbane | UTC |
|---|---|---|
| Application alert began firing | 15:21:10 | 05:21:10 |
| Webhook delivery completed / workflow created | 15:22:14 | 05:22:14 |
| Fixer job began | 15:26:31 | 05:26:31 |
| Actual fixer-process prompt receipt | 15:27:56.295 | 05:27:56.295 |
| Actual fresh-review prompt receipt | 15:31:46.737 | 05:31:46.737 |
| Review verdict pass, no findings | 15:32:40.478 | 05:32:40.478 |
| PR published | 15:32:58 | 05:32:58 |
| Trusted automatic squash merge | 15:34:05 | 05:34:05 |
| Exact DEV release completed | 15:43:44 | 05:43:44 |
| Automatic production child created | 15:44:06 | 05:44:06 |
| First successful user request after continuous 500s | 15:50:02.995 | 05:50:02.995 |
| Application alert cleared | 15:52:10 | 05:52:10 |
| Production release completed | 15:52:35 | 05:52:35 |
| Controller completed | 15:52:57 | 05:52:57 |

Alert-to-fixer prompt: **6m46.295s**. Alert-to-first HTTP 200: **28m52.995s**. Alert-to-application-clear: **31 minutes**.

### Exact release identity and checks

- Candidate:  d8a6c13b3241e15b5a4da4b150e982d023b7e68a.
- Squash merge: e61322b4fcceff421957450a0c67c85256cbe961.
- Real candidate CI: [40165940090](https://github.com/alanlima/pawlocal/actions/runs/40165940090), with passing frontend/backend jobs.
- Exact producers: [DEV 40166007396](https://github.com/alanlima/pawlocal/actions/runs/40166007396), [PROD 40166598515](https://github.com/alanlima/pawlocal/actions/runs/40166598515).
- Both release records bind image sha256:8ef7aaa6572fdc5ca20c9565878d28719cdeffe3d6f1da9fe1867166858b7f73.

The archived traffic segment contains **812 HTTP 500 responses followed by 217 HTTP 200 responses**, no later failure in that segment, and a maximum logged gap of 3.037282 seconds. Successful observations span about 465 seconds and include the alert clear. Process metadata supports continuity of the same user generator.

The separate pre-publication check receipt has four null outcomes because enforcement was disabled. It does not establish successful affected/main reproduction or candidate validation. Actual candidate CI and the actual fresh model-review verdict are separate evidence.

![Original PR392 merge screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/pr392-merged.png)

*Original screenshot of the automatic merge. Its automation-generated PR description is not proof of reproduction checks; those optional outcomes were null. Use the actual CI run and receipts described above.*

![Original controller success screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/application-controller-success.png)

*Operational jobs completed successfully. Disabled stable-recovery receipts still say recovery_verified=false, with no observations and a zero-second window; the finalizer recorded RELEASE_COMPLETED_UNVERIFIED and left #390 open.*

## E10 — owner-approved monitoring correction

The application rule entered **NoData at 15:53:10** after the application recovered. Selecting only a 5xx series can return no series when a repaired process has successful-request telemetry but no error series. A read-only test found the old expression empty, matching total traffic about 0.47 requests/second, and the proposed conditional fallback equal to zero.

The owner explicitly approved changing production query A only. At **17:16:03 Brisbane / 07:16:03 UTC**, the platform agent saved the error rate with a conditional zero fallback: errors OR zero multiplied by matching total-request rate. Unlike an unconditional zero, this remains NoData if both rate expressions lack matching telemetry. Threshold, routing, visible labels, datasource, timing and NoData/Error policies were preserved. No B expression was exposed or edited.

This was a **manual, owner-approved monitoring intervention**, separate from E07 and from the unrelated PR #395 in E08.

| Final observation | Brisbane | UTC |
|---|---|---|
| Query A saved | 17:16:03 | 07:16:03 |
| History: NoData to Normal, reason Updated | 17:16:14.135 | 07:16:14.135 |
| Natural resolved notification delivered successfully | 17:17:49 | 07:17:49 |
| Receiver logged resolved_ignored, zero firing records | 17:17:49.379 | 07:17:49.379 |
| Later scheduled observation again Normal / zero | About 17:19:44 | About 07:19:44 |
| Final bounded GitHub observation: no new incident run | Through 17:20:31 | Through 07:20:31 |

The final retained excerpt contains **180 user-generated requests, all HTTP 200**, from 17:14:05.581610 through 17:20:30.482081. Its maximum logged gap is 2.277544 seconds. No agent-generated fault, traffic restart or manual webhook was used for this final verification.

### What the final evidence proves

The independent post-change audit accepted the exact approved expression, matching visible rule settings, multiple scheduled Normal/zero observations, continuing successful traffic and natural receiver-side resolved ignore. The incident-run list remained unchanged in the bounded observation. [PR #393](https://github.com/alanlima/pawlocal/pull/393) supplied the firing-only receiver/controller minimum; [#391](https://github.com/alanlima/pawlocal/issues/391) records its acceptance.

Receiver and delivery records correlate by time, environment and outcome; no shared notification identifier provides an exact join. Grafana displayed delivery success, not a captured HTTP response code. HTTP 204 follows from the reviewed handler branch and is not presented as a packet capture. Full private Grafana screenshots, selected receiver events and original artifacts remain in the local archive; the public observation record is sanitized.

The original unsuccessful runs and disabled-policy finalizer states remain unchanged. This is a bounded observed demonstration, not a claim that every guard passed, that NoData was repaired autonomously, or that future uptime is guaranteed.
