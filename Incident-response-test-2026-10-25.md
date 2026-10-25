# Incident-response test — 25 October 2026

[Scenario Evidence](Scenario-Evidence) · [Recovery](Incident-response-test-2026-10-25-Recovery) · [Failure scenarios](Incident-response-test-2026-10-25-Failures)

## Result

The campaign began with failed run **40153656756**. A later, distinct attempt **40165287950** demonstrated automatic application repair: firing alert, fixer, independent model review, real candidate CI, automatic squash merge and exact development-to-production release. Continuing user traffic changed from HTTP 500 to HTTP 200.

An error-only alert query then entered NoData. A separate automatic run deployed an unrelated sorting change without fixing that condition. After explicit owner approval, production query A was corrected manually. Grafana subsequently evaluated Normal/zero; its natural resolved notification was ignored by the receiver and produced no new incident workflow in the captured window.

This demonstrates observed end-to-end application remediation **with an explicit manual monitoring intervention**. It does not claim that the NoData defect was cured automatically or that disabled recovery policies passed. Earlier failed/cancelled runs retain their original outcomes.

## Scenario index

All times are **25 October 2026, Australia/Brisbane (UTC+10)**. Run IDs link to GitHub; detailed pages identify the sources and limits.

| ID | Scenario / run | Observed result |
|---|---|---|
| E01 | [Original generation change — 40153656756](https://github.com/alanlima/pawlocal/actions/runs/40153656756) | Alert cleared/refired; publication rejected the changed generation at 12:24. No PR or release. |
| E02 | [Manual signed replay — 40154604078](https://github.com/alanlima/pawlocal/actions/runs/40154604078) | PR #371 and DEV release completed; recovery observer failed at 13:03. No production promotion. |
| E03 | [Early automatic production chain — 40158053059](https://github.com/alanlima/pawlocal/actions/runs/40158053059) | PR #380 and production release completed; production recovery failed at 14:08. Earlier alert clear was not caused by that production release. |
| E04 | [Toggle rollout — 40162273413](https://github.com/alanlima/pawlocal/actions/runs/40162273413) | PR #379 deployed to DEV. Separate production runtime drift was diagnosed; DEV was not shown to have overwritten PROD. |
| E05 | [40162944694](https://github.com/alanlima/pawlocal/actions/runs/40162944694) / [40162944510](https://github.com/alanlima/pawlocal/actions/runs/40162944510) | Unsupported bot-input wildcard stopped both attempts before model execution. One input was resolved NoData; the other was a genuine firing application alert. |
| E06 | [Owner cancellation — 40165073068](https://github.com/alanlima/pawlocal/actions/runs/40165073068) | Fixer produced a candidate; cancellation stopped review upload. Publisher then failed on the missing review artifact. No release. |
| E07 | [Actual application repair — 40165287950](https://github.com/alanlima/pawlocal/actions/runs/40165287950) | PR #392 merged automatically; exact DEV/PROD release; first HTTP 200 at 15:50:02.995, alert clear at 15:52:10. |
| E08 | [Unsupported NoData remediation — 40167180526](https://github.com/alanlima/pawlocal/actions/runs/40167180526) | PR #395 changed sorting/pagination and deployed successfully; the production rule still showed NoData. |
| E09 | [Resolved admission no-op — 40167196341](https://github.com/alanlima/pawlocal/actions/runs/40167196341) | Queued resolved notification ignored at 16:24:40 with enforcement disabled. Model/publication/release jobs skipped. |
| E10 | Owner-approved query correction and natural receiver ignore | Query saved 17:16:03; Normal history 17:16:14.135; resolved delivery/receiver ignore 17:17:49; no new run through 17:20:31. |
| E11 | [Authorization #125](https://github.com/alanlima/pawlocal/actions/runs/40169176028) / [#126](https://github.com/alanlima/pawlocal/actions/runs/40172698845) | PR #393 description edits after merge retriggered ordinary authorization. Rejected because the PR was closed; these were not deployment failures. |

## Generated-document catalogue

The documentation was consolidated into these scenario pages rather than copied into overlapping guides. Relative filenames below identify records in the owner's local test archive; they are not public download links. No machine-specific paths, raw telemetry or credentials are published.

| Generated material | What it contributes | Wiki summary |
|---|---|---|
| Main evidence-report.md; orchestrator-notes.md | Original attempt, campaign chronology, decisions, approvals, agent handoffs and completion audit | This index and both detailed pages |
| generation-guard-assessment.md; fresh-generation-diagnosis.md | Original strict generation rejection and retry analysis | Failure scenarios E01 |
| Fresh-attempt report; development-recovery-blocker.md; continuation-assessment.md | Signed replay, DEV observer failure and inability to resume the failed attempt | E02 |
| Early production report; notes.md; owner-revert-followup-notes.md; later reconciliation notes | Exact release chain, traffic-stop timing, NoData and owner revert after failure | E03 |
| Toggle implementation/backlog drafts; rollout journals; runtime investigation | Default-off toggle, observed runtime drift, unexecuted reset proposal and deferred policy review | E04 and automation changes |
| Bot-failure reports; corrected-workflow rollout journal; authorization recovery/probe records | Startup failure before the model, PR #386 and the distinction between App-status repair and protected owner approval | E05 and automation changes |
| Cancelled-run report; independent-cancellation-review.md; second-independent-cancellation-review.md | Two independent confirmations of the missing-review artifact cascade | E06 |
| Genuine-run report; independent-evidence-audit.md; original phase receipts | Automatic application repair, exact identity chain, real CI and continuous traffic recovery | Recovery E07 |
| NoData follow-up report; unsupported-remediation-review.md; receiver-rollout-verification.md | Automated pass versus independent scope NO-GO, unrelated release and receiver deployment provenance | E08 / E09 |
| Resolved-noop report and selected preflight proof | Actual controller rejection of resolved input with the toggle off | E09 |
| DEV and PROD query proposals; scratch evaluation notes; change-record.md; monitor-evidence-report.md; independent-postchange-audit.md; approval record | Conditional zero fallback, explicit approval, manual save, later Normal, natural resolved delivery and independent final audit | Recovery E10 |
| Scenario journals; screenshot/evidence manifests; final-report-manifest.json | Contemporaneous notes, source artifacts, file sizes and SHA256 integrity checks | Evidence handling below |
| Freshly checked authorization logs for #125 / #126 | Exact closed-PR rejection and metadata trigger | E11 |

Historical publication drafts and the unexecuted production-reset proposal are work products, not additional successful tests or live authorizations. Final PRs/issues and actual run records take precedence over those drafts.

## Evidence handling and verification limits

- The final local audit verified **156 files** across the genuine-repair, NoData-follow-up, resolved-noop, query-diagnosis and approved-correction bundles. This count excludes older scenario bundles and is not a count of files published to this Wiki.
- This publication includes five unchanged, visually reviewed GitHub screenshots, a [sanitized observation record](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/2026-10-25/observations.json) and a [source/asset catalogue](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/2026-10-25/catalogue.json). Private Grafana screenshots and raw artifacts remain local.
- Agent-process prompt timestamps are observed; provider-side first receipt and the original Lambda ingress time are not established.
- Actual PR CI passed in E07/E08. Separate optional reproduction/candidate-check outcomes were null under disabled enforcement; null is not pass.
- Formal finalizer states for the later releases remain RELEASE_COMPLETED_UNVERIFIED. The independent audit accepts the bounded observation, not retrospective guarded certification or indefinite uptime.
- Broader policy decisions remain deferred in [#374](https://github.com/alanlima/pawlocal/issues/374). The firing-only implementation [#391](https://github.com/alanlima/pawlocal/issues/391) was accepted after source tests, independent review, rollout and natural resolved-ignore evidence.
