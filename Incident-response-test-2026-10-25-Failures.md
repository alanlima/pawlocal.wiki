# Failure scenarios and automation fixes

[Campaign index](Incident-response-test-2026-10-25) · [Successful recovery](Incident-response-test-2026-10-25-Recovery)

All times are Brisbane (UTC+10) on 25 October 2026. These attempts are distinct; a later success does not resume or change an earlier failed run.

## E01 — alert generation changed before publication

[40153656756](https://github.com/alanlima/pawlocal/actions/runs/40153656756) admitted the 12:13:10 firing generation. The alert briefly cleared at 12:15:10 and fired again at 12:16:10. Validation and fresh review passed, but publication rejected the newer generation at 12:24:13. The run failed before creating a PR; merge and deployment did not occur.

This explains the original guard rejection. A brief Normal state did not prove recovery or explain why the metric cleared during the traffic test.

![Original publication rejection](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/generation-rejection.jpg)

*Original GitHub failure trace; the candidate did not reach publication.*

## E02 / E03 — release progress without proven production recovery

- **Manual signed replay:** [40154604078](https://github.com/alanlima/pawlocal/actions/runs/40154604078) was an explicitly initiated replay, not a spontaneous new Grafana event. [PR #371](https://github.com/alanlima/pawlocal/pull/371) merged and DEV verified. The pinned recovery observer failed at 13:03 after the separately approved DEV query correction. No production promotion was established.
- **Early automatic chain:** [40158053059](https://github.com/alanlima/pawlocal/actions/runs/40158053059) produced [PR #380](https://github.com/alanlima/pawlocal/pull/380), a measured DEV recovery window and [production release 40160242394](https://github.com/alanlima/pawlocal/actions/runs/40160242394). Production recovery observation failed at 14:08:25. The owner revert at 14:08:43 occurred afterward. The earlier alert clear at 13:38:10 preceded the repaired production release; the local traffic record had also ended beforehand. Neither establishes repair-caused recovery.

The reports distinguish release completion from recovery, operator actions from automated behavior, and known failure from uncertain release/lease state.

## E04 — temporary enforcement toggle and runtime drift

[PR #379](https://github.com/alanlima/pawlocal/pull/379) introduced the owner-requested default-off incident-policy toggle; [DEV 40162273413](https://github.com/alanlima/pawlocal/actions/runs/40162273413) completed. Later actual runtime inspection found a separate production deployment of an older image. It was not evidence that the DEV release overwrote PROD. The prepared production-reset proposal was not executed by the orchestrator.

The configured bot-user requirement was retained in the corrected workflow. After PR #393, firing status became a minimum independent of the optional enforcement toggle; earlier off-mode runs had admitted resolved records. Broader guard selection/restoration remains a review item in [#374](https://github.com/alanlima/pawlocal/issues/374); the test is not an endorsement of permanently disabling controls.

## E05 — bot-input startup failure before model execution

[40162944694](https://github.com/alanlima/pawlocal/actions/runs/40162944694) admitted a resolved NoData record, while [40162944510](https://github.com/alanlima/pawlocal/actions/runs/40162944510) had a genuine firing application alert. Both stopped because the action rejected an unsupported wildcard bot-input value. Neither reached actual model receipt.

[PR #386](https://github.com/alanlima/pawlocal/pull/386) corrected the configured bot handling and related publication/scheduling failures. It preserved the bot-user guard. Its merge and subsequent rollout are recorded separately from the failed runs. The authorization probe demonstrated App-status publication; it did not establish protected human approval where the external Environment lacked reviewer rules. That separate gap remains tracked in [#387](https://github.com/alanlima/pawlocal/issues/387).

![Original bot-input failure](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/bot-startup-failure.png)

*Action input rejection is not a failed model repair: execution stopped before the model ran.*

## E06 — cancellation caused a missing review artifact

[40165073068](https://github.com/alanlima/pawlocal/actions/runs/40165073068) began from a resolved notification after traffic stopped. The fixer produced a candidate. The owner cancelled the review at 15:25:29; its later model/result/upload steps were skipped.

The publisher nevertheless continued and failed at publisher.py line 241 while fetching the missing **review** artifact. The candidate artifact existed. Two independent reviewers confirmed the cancellation cascade from primary annotations, logs and artifact inventory. This is distinct from an earlier line-235 **candidate** download failure with the same generic exception wording. It does not prove that an uncancelled run would have succeeded.

![Original cancelled-run result](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/owner-cancelled-run.png)

## E08 — a green pipeline repaired the wrong symptom

After the genuine application's recovery, **DatasourceNoData** fired at 15:53:10. [40167180526](https://github.com/alanlima/pawlocal/actions/runs/40167180526) received successful-request diagnostics but produced [PR #395](https://github.com/alanlima/pawlocal/pull/395), moving rating ordering into SQL before pagination and adding regression coverage.

The automated reviewer passed it; real candidate CI passed; automatic DEV and [PROD 40168435238](https://github.com/alanlima/pawlocal/actions/runs/40168435238) releases completed. A separate independent scope reviewer issued **NO-GO as a repair for NoData**: the change did not alter the query, telemetry or exporter. Production still showed NoData after deployment. The finalizer recorded RELEASE_COMPLETED_UNVERIFIED and left [#394](https://github.com/alanlima/pawlocal/issues/394) open.

The generic search/detail prompt received the actual alert and successful telemetry context; this was not proof that those inputs were omitted. Optional reproduction/candidate policies were disabled. Ordinary CI established code checks, not relevance to the admitted telemetry symptom. The later manual query correction must not be credited to PR #395.

## E09 — why PR #393 was required

[PR #393](https://github.com/alanlima/pawlocal/pull/393) addressed two observed automation defects:

1. **Resolved alerts could start repairs with policy enforcement off.** The receiver now filters authenticated records to Firing before dispatch, and controller admission independently ignores resolved-only input before quota, issue or model side effects. Mixed records select only firing children. The status minimum is independent of the optional enforcement toggle.
2. **Publication continued after cancellation.** The publisher now excludes cancelled workflows, while finalization still records the outcome.

Bot-user handling and the other optional policy-toggle behavior were preserved. The patch did not repair application code or change the NoData query. It passed 121 targeted checks, hosted CI and independent reviews.

Receiver deployment was verified in [DEV 40166683740](https://github.com/alanlima/pawlocal/actions/runs/40166683740) at 15:49:49 and [PROD 40168435238](https://github.com/alanlima/pawlocal/actions/runs/40168435238) at 16:18:31. [Queued run 40167196341](https://github.com/alanlima/pawlocal/actions/runs/40167196341) then ignored resolved input at controller admission with enforcement off. Because it had been created before the receiver deployment, that queued case alone did not prove receiver-side no-dispatch. The natural resolved delivery at 17:17:49 supplied that later live proof; see [Recovery E10](Incident-response-test-2026-10-25-Recovery).

Mixed/cancellation branches are covered by source tests; no artificial production probe was generated solely for acceptance. Source/package rollout evidence is not a direct AWS code-hash readback.

## E11 — red authorization checks after an already completed merge

| Check | Trigger and failure |
|---|---|
| [#125 / 40169176028](https://github.com/alanlima/pawlocal/actions/runs/40169176028), 16:28 | PR #393 description edited after its 15:45 merge; ordinary approval rejected a closed PR. |
| [#126 / 40172698845](https://github.com/alanlima/pawlocal/actions/runs/40172698845), 17:25 | Another final evidence-description update retriggered the same closed-PR rejection. |

Both logged **Ordinary approval denied: Ordinary PR is not open or is draft**. The workflow subscribes to edited pull-request events and allows them to reach the open-PR predicate. Earlier [pre-merge check #122](https://github.com/alanlima/pawlocal/actions/runs/40166080692) passed.

These red metadata checks did not undo the merge or indicate a failed deployment. Related green authorization #124, DEV #486 and PROD #17 belong to **PR #395 / commit 6d240648**, not to these PR #393 description edits. Production's Manually run by github-actions[bot] label denotes workflow_dispatch used by the automatic promoter; it does not show a human starting that release.

The missing early closed-PR filter is documented as an explanation, not claimed as an implemented fix. No workflow code was changed by this Wiki publication.
