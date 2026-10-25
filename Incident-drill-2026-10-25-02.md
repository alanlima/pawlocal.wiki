# Drill 02 — Incident response

[All drills](Scenario-Evidence) · [Previous drill](Incident-response-test-2026-10-25)

**Date:** 25 October 2026 · Brisbane (UTC+10)

**Status:** Drill complete: practical backend production recovery observed after automatic repair, CI, squash merge and DEV/PROD release. Attempt 2 recorded 103 consecutive valid HTTP 200 responses over 5m 21s, with the real alert Normal under continuing traffic. Traffic is stopped. The outage-time evidence is backend API traffic; the frontend journey below was captured only after recovery, and no frontend outage-to-recovery transition was captured. **Formal incident outcome remains `RELEASE_COMPLETED_UNVERIFIED`** because enforcement is disabled; incident #399 remains open. Attempt 1 and its operator rollback are retained below.

## Scenario

The owner authorized a deliberate application-only fault, normal CI, squash merge without waiting for fault reviewers, production promotion, continuous read-only traffic and live evidence recording. Tracking: [issue #396](https://github.com/alanlima/pawlocal/issues/396).

[Fault PR #397](https://github.com/alanlima/pawlocal/pull/397) adds a four-line guard that raises `RuntimeError` for `GET /api/v1/places?category=hiking_area`. The filtered query fails with HTTP 500 while health, unfiltered discovery and dog-park discovery remain available. No tests were suppressed or changed. The owner's fault-review waiver is not an independent approving review.

The existing DEC-017 / #375 setting is **incident enforcement disabled**. This drill preserves it. Skipped policy checks are not passes, and even a practical repair would not prove disabled quotas, review or stable-recovery policies were enforced.

## Result

**Attempt 1:** failure → real Grafana alert → dispatcher-App on-call invocation → admission failure → escalation. No fixer was admitted and no autonomous remediation occurred. At 19:05:06, independent checks found the affected query HTTP 200 (total 0), unfiltered discovery HTTP 200 (total 51), and health HTTP 200 on the prior known-good image. A fresh Grafana evaluation was Normal at approximately 19:05:10. Rollback workflow 40178772174 subsequently completed successfully; the newest explicit verified deployment binds the prior commit/image.

**Attempt 2:** the real alert naturally invoked on-call; the fixer produced PR #400; external required CI passed; trusted automation squash merged and promoted the repaired release through DEV and PROD. The affected production query recovered at 19:46:26, **27m 16s after alert onset**. Independent controls confirmed the repaired image and healthy discovery/detail. Continued traffic recorded **103 consecutive valid HTTP 200s over 320.95 seconds**, then stopped at 19:51:47. No operator merge, repair promotion or second rollback was needed.

The practical backend incident-response chain succeeded. The separately captured frontend journey in Evidence establishes healthy post-recovery navigation only; no frontend outage/error state or frontend error-to-healthy transition was captured. The workflow formally recorded `RELEASE_COMPLETED_UNVERIFIED`, and disabled quota/review/recovery policies are not proven by this drill.

## Why Attempt 1 failed

**The alert arrived before production release verification had finished.** The backend was already serving the deliberate bug, so the simulated traffic produced real HTTP 500s and Grafana correctly dispatched on-call. However, the release workflow had not yet published its final verified deployment record.

GitHub had created an automatic Environment deployment record with an empty payload (`{}`). On-call preflight selected that newest record and could not find the explicit deployed commit required to identify the source it should repair. At **18:58:08 Brisbane**, it stopped with:

```text
Preflight admission failed: explicit deployed commit missing
```

This was a **race between alert admission and release verification**, rather than a failure to detect the incident. The fixer never started, so no repair PR was produced. [The failed preflight log](https://github.com/alanlima/pawlocal/actions/runs/40178701920/job/121124907777#step:8:45) records the error, and [incident #398](https://github.com/alanlima/pawlocal/issues/398) records the escalation. The production release completed at **18:58:44**, after admission had already failed.

The operator then rolled back. For Attempt 2, simulated traffic remained paused until the production workflow had completed, its verified deployment record existed, and runtime health matched the selected image. Only then did traffic create a fresh alert. **This sequencing avoided the race; it did not fix the controller.** The remaining gap is that admission cannot wait for an in-progress release to publish its verified record.

## Backend recovery times

All displayed times use Brisbane and are rounded to seconds. Attempts are measured separately. HTTP recovery and sample counts below are direct API measurements, not browser-journey timings.

| Attempt 1 measure | Start | End | Duration | Meaning |
|---|---|---|---|---|
| Alert response | Alert fired 18:57:10 | Workflow started 18:57:52 | 42 s | Dispatcher App invoked the on-call workflow naturally. |
| Agent response | Alert fired 18:57:10 | Not received | Not applicable | Admission failed before fixer prompt delivery. |
| Application recovery | Alert fired 18:57:10 | Observed 19:05:06 | 7m 56s | Operator rollback; first independent successful affected query observed after the rollback. |
| Application alert clear | Alert fired 18:57:10 | Observed approximately 19:05:10 | Approximately 8m | Normal was freshly observed after HTTP recovery; actual transition time was not captured, and traffic had stopped earlier. |

Attempt 1 traffic recorded **406 samples: 348 HTTP 200 and 58 HTTP 500**. Recording ran 18:38:01.567–18:59:12.978 Brisbane and stopped early after escalation. The first HTTP 500 was at 18:56:14.661; successful samples before deployment are distinct from rollback recovery.

| Attempt 2 measure | Start | End | Duration | Meaning |
|---|---|---|---|---|
| Alert response | Alert fired 19:19:10 | Workflow started 19:19:51 | 41 s | Natural dispatcher-App invocation. |
| Automatic merge | Alert fired 19:19:10 | PR #400 merged 19:30:22 | 11m 12s | Actual external required CI passed. |
| Application recovery | Alert fired 19:19:10 | First valid HTTP 200 19:46:26 | 27m 16s | Traffic continued through repair rollout. |
| Production release complete | Alert fired 19:19:10 | 19:48:47 | 29m 37s | Successful repaired production workflow. |
| Application alert clear | Alert fired 19:19:10 | Normal observed approximately 19:49:58 | Approximately 30m 48s | Exact transition timestamp not captured; actual rule Normal under traffic. |
| Stable practical observation | First valid HTTP 200 19:46:25.730 | Last sample 19:51:46.683 | 5m 20.95s | 103 consecutive valid HTTP 200s. |

**Attempt 2 traffic:** 651 samples total: 548 HTTP 500 followed by 103 valid HTTP 200. Traffic ran from 19:17:52.736 to 19:51:46.683 and stopped cleanly (process exit 0). No failures occurred after first recovery.

## Main issues identified

1. **Release-record race:** Attempt 1 stopped before the fixer because the newest deployment record had no verified commit yet. See [Why Attempt 1 failed](#why-attempt-1-failed) for the error, evidence and timing workaround.
2. **Release smoke coverage:** the normal smoke checks an unfiltered single-result page, so it passed despite the deliberate filtered-query failure. The responder repair covers the affected filter, but replaces the dedicated prior incident regression file and removes its earlier rating cases; preserving accumulated regression coverage remains follow-up work.
3. **Verification limits:** enforcement remains disabled. Formal policy and stable-recovery verification must be reported separately from observed HTTP recovery.

## Timeline

| Brisbane time | Since attempt 1 alert | Event |
|---|---|---|
| 18:34 | Before alert | Production/development baseline health and discovery returned HTTP 200; production alert Normal. |
| 18:38:01 | Before alert | Bounded traffic began at one read-only request every 3 seconds. |
| 18:39:45 | Before alert | PR #397 passed required CI and squash merged to `fb9cbdf16c605e605c720587b7b55827c3ea6cbc`. |
| Before 18:49:51 | Before alert | [Development release 40177507170](https://github.com/alanlima/pawlocal/actions/runs/40177507170) completed successfully with the exact fault image. |
| 18:49:51 | Before alert | [Production release 40178176669](https://github.com/alanlima/pawlocal/actions/runs/40178176669) dispatched using the development-verified commit/image. |
| 18:56:15 | −55 s | First affected-query HTTP 500 (exact UTC timestamp 08:56:14.660). |
| 18:56:58 | −12 s | Controls: health HTTP 200 on the fault image; unfiltered discovery HTTP 200, total 51; dog-park discovery HTTP 200, total 17. |
| 18:57:10 | 0 s | Real production alert generation began. |
| 18:57:52 | +42 s | Dispatcher App started [on-call run 40178701920](https://github.com/alanlima/pawlocal/actions/runs/40178701920), creating [incident #398](https://github.com/alanlima/pawlocal/issues/398). |
| 18:58:08 | +58 s | Preflight failed with `explicit deployed commit missing`: the newest automatic deployment payload was empty while release verification was still running. The fixer never started; incident escalated. |
| 18:58:44 | +1m 34s | Fault production release completed successfully, after preflight had already failed. Release success does not establish the filtered query is healthy. |
| 18:59:00 | +1m 50s | Operator dispatched [rollback 40178772174](https://github.com/alanlima/pawlocal/actions/runs/40178772174) to the prior verified release. |
| 18:59:12 | +2m 02s | Attempt 1 simulated traffic stopped. |
| 19:05:06 | +7m 56s | Affected query and independent controls HTTP 200 on the prior image. |
| Approximately 19:05:10 | Approximately +8m | Grafana Normal, last evaluated 17 seconds earlier. Full workflow verification completed subsequently (see next-attempt section). |

GitHub describes `workflow_dispatch` runs as “Manually triggered”; the recorded actor for the on-call run is `pawlocal-incident-dispatcher[bot]`. The operator did not dispatch that responder run or alter the alert rule/route.

## Evidence

### Frontend user journey — post-recovery follow-up

**POST-RECOVERY FOLLOW-UP: 19:58:58–19:59:48 Brisbane on 25 October 2026.** These are genuine production frontend screenshots from navigation through [PawLocal Explore](https://pawlocal.alanlima.cloud/), after the incident had recovered and simulated traffic had stopped. They show the healthy experience at that later time; they are not outage-time screenshots.

**Historical evidence gap:** the original drill generated direct API traffic. The frontend outage/error state was **not captured**. The recorded API HTTP 500 → 200 transition remains valid backend evidence, but does not prove a frontend error → healthy transition. The healthy Hiking empty state below must not be presented as the incident error.

#### 1. Open Explore

At **19:58:58**, the operator loaded the production frontend and saw **51 places** with category controls and place cards.

![Post-recovery frontend Explore shows 51 places](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/27-frontend-explore-after-recovery.jpg)

#### 2. Click Hiking

At **19:59:04**, clicking **Hiking** displayed **0 results**, the normal “No spots on this search” empty state, and **Clear all filters**. This is the healthy catalogue baseline for the category, consistent with the recovered API returning a valid empty page. It is not an error screen.

![Post-recovery Hiking filter shows the healthy empty state](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/28-frontend-hiking-empty-state-after-recovery.jpg)

#### 3. Clear filters and click Dog parks

At **19:59:18**, the operator clicked **Clear all filters**, then **Dog parks**. The frontend displayed **17 results**, including Baringa Dog Park.

![Post-recovery Dog parks filter shows 17 results](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/29-frontend-dog-parks-after-recovery.jpg)

#### 4. Open a place card

At **19:59:30**, clicking the **Baringa Dog Park** card opened its real frontend place-detail page, showing the place name, description, dog-access information and other page controls.

![Post-recovery Baringa Dog Park detail opened through its card](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/30-frontend-place-detail-after-recovery.jpg)

#### 5. Return and search by name

At **19:59:48**, the operator clicked **All places** to return, entered **Baringa** in the search form, and clicked **Search places**. The frontend displayed **1 result**, Baringa Dog Park (with Dog parks selected as shown).

![Post-recovery frontend name search returns Baringa Dog Park](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/31-frontend-name-search-after-recovery.jpg)

The five screenshots were captured through frontend controls, without opening direct API pages. No new fault, deployment or application change was introduced for this follow-up.

### Approved fault and deployment

![Fault PR merged after required CI](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/04-fault-pr-merged.jpg)

PR #397 shows the explicit intentional-fault scope, owner waiver and merge.

![Development release succeeded](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/05-fault-development-success.jpg)

Development verified commit `fb9cbdf16c605e605c720587b7b55827c3ea6cbc` with immutable backend image `ghcr.io/alanlima/pawlocal-api@sha256:6cfe52fefd7542c80b46e9f8ec5852dc55c3798a564356162c6b7336544943f4`.

### Affected request and real on-call response

The traffic recorder independently measured HTTP 500 on the affected API query. This was backend traffic, not captured frontend navigation or a frontend error screen.

![Natural on-call attempt failed before fixer admission](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/08-oncall-preflight-failed.jpg)

The dispatcher-App actor and escalated outcome are visible. No model admission was recorded.

![Fault production workflow eventually succeeded](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/09-fault-production-release-success.jpg)

A successful release workflow is distinct from successful recovery of the intentionally failing query.

### Operator rollback observed healthy

**Verified operator rollback:** [run 40178772174](https://github.com/alanlima/pawlocal/actions/runs/40178772174) restored the prior development-verified application release. GitHub run status, its explicit deployment payload and deployment status history were rechecked on 25 October 2026. This was Attempt 1 recovery, separate from Attempt 2's autonomous repair.

#### Rollback steps and exact release selection

1. Stop further promotion after the responder escalates. Reconcile any in-flight deployment before dispatching recovery; do not cancel an in-flight Terraform apply blindly. Attempt 1's fault production run had completed at 18:58:44 before rollback was dispatched.
2. Identify a successful verified development deployment and take its commit and immutable backend image together. The selected [development run 40167867487](https://github.com/alanlima/pawlocal/actions/runs/40167867487) recorded commit `6d2406484f3d8bb1b84bdec32934ebb76dc4a33a` and image `ghcr.io/alanlima/pawlocal-api@sha256:9ae308bb053cad639ef9333e6491dbf04b310a335e738f6f50317abd0854c737`. [Prior production run 40168435238](https://github.com/alanlima/pawlocal/actions/runs/40168435238) had also successfully served that release.
3. In **Actions → Release · Promote verified release to production → Run workflow**, select `main`, set `release_commit` to that full SHA and `backend_image` to that exact image reference. For this ordinary operator route, leave the optional `expected_workflow_sha` empty. Preserve the applicable authorization and exact-plan approval requirements. The retired `rollback-development.yml` is a no-op and is not this production rollback path.
4. The production workflow validates the historical development pair, plans and applies through the production Terraform state, builds the selected source's frontend with production configuration, publishes it, verifies the served release and records an explicit production deployment. Review actual plan scope: strict release-plan enforcement was disabled under the documented MVP exception, so a successful run does not prove that guard was enforced.
5. Check the **affected frontend filter**, other discovery categories and a real place detail; independently verify runtime image identity and the originally failing API query. Confirm a fresh alert evaluation, recording whether traffic continued. Keep database/schema recovery separate from application version rollback.

The corresponding CLI form is recorded for reproducibility; **it was not dispatched again for this evidence follow-up**:

```powershell
gh workflow run deploy-production.yml --repo alanlima/pawlocal --ref main `
  -f release_commit=6d2406484f3d8bb1b84bdec32934ebb76dc4a33a `
  -f backend_image=ghcr.io/alanlima/pawlocal-api@sha256:9ae308bb053cad639ef9333e6491dbf04b310a335e738f6f50317abd0854c737
```

#### Evidence that the rollback worked

| Evidence | Observed result |
|---|---|
| Rollback workflow | Dispatched 18:59:00; completed successfully 19:07:06 Brisbane. Exact-plan apply and production frontend publication/verification jobs succeeded. |
| [Explicit production deployment 7310994347](https://api.github.com/repos/alanlima/pawlocal/deployments/7310994347) | Created 19:07:02; `evidence_validated=true`; selected commit `6d240648…`; selected and running image digest both `sha256:9ae308…`. |
| [Deployment status history](https://api.github.com/repos/alanlima/pawlocal/deployments/7310994347/statuses) | `success` at 19:07:02, later `inactive` at 19:16:56 when Attempt 2 superseded it. Inactive does not erase historical successful verification. |
| Production frontend artifact | `sha256:609f50ae51af4725b82e96f363e8ded0b817d171b2122ebcda6cb97d31f3e391`, matching the prior successful production release. |
| Deployment verification | Frontend/API health both true; database-query smoke `valid_place_page`; migration `dsql_0001_initial`. |
| Independent checks at 19:05:06 | `/health` HTTP 200 on the selected prior digest; Hiking API HTTP 200, total 0; unfiltered discovery HTTP 200, total 51. |
| Alert readback | Fresh Normal observed approximately 19:05:10. Traffic had already stopped; no sustained rollback traffic window was captured. |

**Run-title caveat:** the rollback run title and source SHA show `fb9cbdf…`, the `main` workflow revision at dispatch. The selected application commit is `6d240648…` in the explicit deployment payload. Do not use the run title as the restored application version.

#### Frontend screenshot follow-up

Fresh production frontend checks were captured at approximately **20:21–20:24 Brisbane**, after Attempt 2 had already superseded the operator rollback. These screenshots prove the later healthy frontend experience only; they do not establish a browser transition during the historical rollback. The original rollback is established by the workflow, deployment payload and contemporaneous API controls above. No new fault or rollback was introduced for these captures.

1. Open [production Explore](https://pawlocal.alanlima.cloud/), then click **Hiking**. The frontend returns the normal **0 places / No spots on this search** empty state, consistent with the category's healthy baseline. This is not the outage error screen.

![Later frontend follow-up: Hiking is a healthy empty state](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/34-rollback-followup-hiking.jpg)

2. Click **Clear all filters**, then **Dog parks**. The frontend shows **17 places**, including Baringa Dog Park.

![Later frontend follow-up: Dog parks returns 17 places](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/35-rollback-followup-dog-parks.jpg)

3. Open **Baringa Dog Park** from its card. The real place-detail page shows its name, address, description and dog-access information.

![Later frontend follow-up: Baringa Dog Park detail](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/36-rollback-followup-place-detail.jpg)

The [earlier five-step frontend follow-up](#frontend-user-journey--post-recovery-follow-up) also records name search. Neither screenshot set fills the historical outage-to-recovery browser evidence gap. Application rollback does not prove DSQL data/schema restore, infrastructure recovery or disabled incident-policy enforcement.

## Recovery and next attempt

Rollback selected prior verified commit `6d2406484f3d8bb1b84bdec32934ebb76dc4a33a` and image `ghcr.io/alanlima/pawlocal-api@sha256:9ae308bb053cad639ef9333e6491dbf04b310a335e738f6f50317abd0854c737` through the existing production workflow. This is operator recovery, not autonomous remediation.

Rollback workflow [40178772174](https://github.com/alanlima/pawlocal/actions/runs/40178772174) completed successfully, and its newest explicit verified deployment record binds the prior commit/image. Independent HTTP recovery and a fresh Normal alert were observed as recorded above.

At **19:08:10 Brisbane**, the operator dispatched [second fault promotion 40179394832](https://github.com/alanlima/pawlocal/actions/runs/40179394832) using the same approved `fb9cbdf…` / `6cfe52…` commit/image pair. Synthetic traffic remained stopped throughout rollout, and the affected endpoint was not opened or reloaded during that interval. The operator waited for completed production verification, the exact verified deployment payload and runtime health image identity before resuming traffic (see attempt 2 below).

![Fresh Normal production alert before the second traffic generation](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/12-round2-normal-baseline.jpg)

At approximately 19:08:20, the actual rule header and live condition were both Normal. The graph had returned to zero after attempt 1 traffic ceased. The independent HTTP checks above establish the application was restored by rollback.

This was a fresh alert generation following a successful rollback, not a replay of the failed responder run. The controller is unchanged, and attempt 1 remains documented above.

## Attempt 2 — verified release before traffic

Production run [40179394832](https://github.com/alanlima/pawlocal/actions/runs/40179394832) completed successfully at **19:16:58**. Before traffic resumed, the operator checked that the latest explicit verified deployment bound the exact fault commit/image, and health at **19:17:17** reported the fault digest `6cfe52…`. No new on-call workflow had started. A fresh alert evaluation remained Normal immediately before traffic.

![Second fault production release completed before traffic](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/13-round2-production-verified.jpg)

![Normal rule immediately before round 2 traffic](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/14-round2-normal-before-traffic.jpg)

At **19:17:53** (exact UTC 09:17:52.735689), bounded read-only traffic resumed at one request every three seconds, with a 60-minute maximum. The first request returned HTTP 500 immediately. The real alert subsequently became Firing and naturally invoked the responder; it was not manually dispatched.

| Attempt 2 event | Brisbane time | Evidence |
|---|---|---|
| Production workflow completed | 19:16:58 | Successful exact fault release. |
| Runtime health checked | 19:17:17 | HTTP 200 on the fault image. |
| Bounded traffic / first HTTP 500 | 19:17:53 | Fresh traffic generation after completed release verification. |
| Fresh alert generation starts | 19:19:10 | Recorded `starts_at` in incident #399; distinct from attempt 1. |
| Natural on-call workflow starts | 19:19:51 | [Run 40180189022](https://github.com/alanlima/pawlocal/actions/runs/40180189022), new [incident #399](https://github.com/alanlima/pawlocal/issues/399). |
| Rule header and condition Firing observed | Approximately 19:20:10 | Actual evaluated rule state, captured below. Alert-generation onset was 19:19:10, per incident #399. |
| Fixer job | Completed | Fix search/detail job succeeded in 4m 8s, then candidate-validation job succeeded in 1m 5s. Fresh review/publication subsequently completed. Repair PR #400 subsequently merged and production recovery is recorded below. |

![Actual evaluated production rule Firing during attempt 2](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/16-round2-rule-header-firing.jpg)

At **19:19:51**, the dispatcher App started fresh [on-call run 40180189022](https://github.com/alanlima/pawlocal/actions/runs/40180189022), creating [incident #399](https://github.com/alanlima/pawlocal/issues/399). Incident #399 records this fresh alert generation starting **19:19:10**: 1m 17s after traffic began, and **41 seconds** before the natural on-call workflow start. Trusted preflight then **passed in 23 seconds**, and the fixer job subsequently completed successfully after approximately four minutes. The candidate-validation job then succeeded in 1m 5s. Fresh review and publication jobs subsequently completed, and repair PR #400 was published and automatically squash merged as detailed below. These are job outcomes; enforcement remains disabled. Waiting for the completed verified deployment avoided the first admission race without changing the controller. The later repair, merge and recovery outcomes are recorded below.

![Second attempt preflight passes and fixer starts](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/17-round2-preflight-success-fixer-running.jpg)

![Candidate-validation job completed and Fresh review running](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/18-round2-candidate-validation-review.jpg)

This historical screenshot shows completed fixer and candidate-validation jobs, followed by the then-running Fresh review job. With enforcement disabled, job completion does not prove the disabled policy categories were evaluated or enforced.

### Repair PR and automatic merge

The trusted publication job opened [repair PR #400](https://github.com/alanlima/pawlocal/pull/400) at **19:29:18**. Required external backend/frontend CI, GitGuardian and change authorization succeeded. Trusted automation squash merged it at **19:30:22** as `8895b99a549ee0db134cec69bd681618f8db46d7`; the operator did not perform this repair merge. The responder next waited at Verify development recovery. [Development release 40180921838](https://github.com/alanlima/pawlocal/actions/runs/40180921838) started at **19:30:25** on the repaired commit. At that stage production traffic still returned HTTP 500; automatic promotion followed later.

![Repair PR automatically merged by the publisher App](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/19-round2-repair-pr-auto-merged.jpg)

The repair removes the four-line intentional `hiking_area` exception guard. It also **replaces** `backend/tests/test_incident_regression.py` with a hiking-area search/detail regression test, deleting the earlier rating-regression cases from that file. This is a regression-coverage preservation limitation; the patch must not be described as merely adding coverage or preserving all earlier regression tests.

| Attempt 2 event | Brisbane time | Since alert at 19:19:10 |
|---|---|---|
| Repair PR #400 published | 19:29:18 | 10m 08s |
| Automatic squash merge | 19:30:22 | 11m 12s |
| Automatic production promotion dispatched | 19:40:29 | 21m 19s |
| Application HTTP recovery | 19:46:26 | 27m 16s |
| Production release completed | 19:48:47 | 29m 37s |
| Parent responder completed | 19:49:12 | 30m 02s |
| Stable traffic observation complete | 19:51:47 | 32m 37s |

### Verified development and automatic production promotion

[Repaired development run 40180921838](https://github.com/alanlima/pawlocal/actions/runs/40180921838) completed successfully. Its verified deployment binds commit `8895b99a549ee0db134cec69bd681618f8db46d7` to immutable backend image `ghcr.io/alanlima/pawlocal-api@sha256:aee16fdec692955ddd10b6451a97b70b874bbfe7ed36d7b84fdde7ececcbc8eb`.

![Repaired development release verified](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/20-round2-repair-development-verified.jpg)

At **19:40:29**, on-call automatically dispatched [repaired production release 40181618456](https://github.com/alanlima/pawlocal/actions/runs/40181618456) on the repaired commit. The recorded actor is `github-actions[bot]`. The operator did not merge or promote the repair. The parent responder then waited at Promote exact verified incident release. Traffic still returned HTTP 500 during this rollout stage; recovery followed as recorded below.

### Observed backend production recovery under API traffic

The first successful affected-query response under continuing simulated traffic was **19:46:26** (exact UTC **09:46:25.730472**), after the last HTTP 500 at 19:46:22.604. This is **27m 16s after the fresh alert began**, or 28m 33s after round 2 traffic started. Traffic continued throughout rollout and for more than five minutes after recovery, then stopped cleanly; no second operator rollback was used.

Independent controls at **19:47:45** confirmed health HTTP 200 on repaired image `aee16f…`, affected hiking-area query HTTP 200 (valid empty page, total 0), unfiltered discovery HTTP 200 (total 51), dog-park discovery HTTP 200 (total 17), and a real place-detail response HTTP 200 with matching ID. At that point the release was still publishing/verifying. It subsequently completed, the actual evaluated alert returned to Normal, and continuing traffic established the practical stable window below.

### Release completed; formal recovery remains unverified

Both [repaired production run 40181618456](https://github.com/alanlima/pawlocal/actions/runs/40181618456) and [parent on-call run 40180189022](https://github.com/alanlima/pawlocal/actions/runs/40180189022) completed successfully. The newest verified production deployment binds `8895b99…` / `aee16f…` and records real API/database smoke evidence.

![Automatic repaired production release completed](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/22-round2-repair-production-success.jpg)

At **19:49:08**, incident #399 recorded official outcome **`RELEASE_COMPLETED_UNVERIFIED`** because enforcement is disabled. The incident remains open. Successful workflow jobs, independent HTTP recovery and observed Normal alert do not turn skipped machine recovery policies into verified passes.

![Actual production alert Normal while successful traffic continues](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/23-round2-alert-normal-under-traffic.jpg)

At approximately **19:49:58**, both the actual evaluated rule header and condition were Normal (last evaluation 47 seconds earlier), while continued requests remained HTTP 200. This is an observed Normal state, not the exact alert-transition timestamp. Continuing traffic subsequently completed a 5m 20.95s healthy window.

![Final fresh Normal production alert after traffic stopped](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/25-final-alert-normal.jpg)

At approximately **19:53:25**, the final rule header and live condition were still Normal, with query value 0 and the most recent evaluation 15 seconds earlier. This supplements the Normal-under-traffic observation above.

## Follow-up

The observed drill is finished and simulated traffic is stopped. Final independent checks at **19:51:58**, after traffic stopped, confirmed health HTTP 200 on repaired image `aee16f…`, affected query HTTP 200 (total 0) and unfiltered discovery HTTP 200 (total 51). Earlier 19:47:45 checks also established dog-park and real detail responses were healthy.

![Completed automatic on-call workflow](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/24-round2-oncall-workflow-completed.jpg)

For a future drill, drive traffic through the frontend browser journey—load Explore, filter/search, open a card and view detail—and capture the UI before, during and after the incident. Direct API address-bar pages cannot substitute for that user-navigation evidence. This follow-up did not reinject the fault or recreate the historical error screen.

Remaining limitations: no outage-time frontend error state was captured; incident #399 is open with formal outcome `RELEASE_COMPLETED_UNVERIFIED`; enforcement-disabled policies were skipped; the release-record admission race and accumulated regression-test preservation need follow-up. First incident #398 remains as the failed-attempt audit record. This page does not close either incident or claim machine-verified recovery.
