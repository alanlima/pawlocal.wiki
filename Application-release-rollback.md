# Application release rollback — steps and evidence

**Scope:** Operator rollback of an application release in the existing production environment. This page records the active GitHub Actions path and a successful execution from [drill 02](Incident-drill-2026-10-25-02). Checked 25 October 2026. It does not authorize a new deployment or infrastructure change.

**Action to trigger:** [Release · Promote verified release to production](https://github.com/alanlima/pawlocal/actions/workflows/deploy-production.yml), file `.github/workflows/deploy-production.yml`, dispatched from `main` with a previously verified commit/image pair. There is no separate active rollback button. `rollback-development.yml` is retired; `fullstack-release.yml` deploys the current main revision and is not a historical development rollback selector.

Before execution, confirm schema compatibility, the current deployment outcome, the selected verified release pair, and the applicable owner authorization. If the previous application cannot read the current schema, stop and use the separate recovery decision under [issue #44](https://github.com/alanlima/pawlocal/issues/44). Do not roll back data or Terraform state manually.

**Verified operator rollback:** [run 40178772174](https://github.com/alanlima/pawlocal/actions/runs/40178772174) restored the prior development-verified application release. GitHub run status, its explicit deployment payload and deployment status history were rechecked on 25 October 2026. This was Attempt 1 recovery, separate from Attempt 2's autonomous repair.

## Rollback steps and exact release selection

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

## Evidence that the rollback worked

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

## Frontend screenshot follow-up

Fresh production frontend checks were captured at approximately **20:21–20:24 Brisbane**, after Attempt 2 had already superseded the operator rollback. These screenshots prove the later healthy frontend experience only; they do not establish a browser transition during the historical rollback. The original rollback is established by the workflow, deployment payload and contemporaneous API controls above. No new fault or rollback was introduced for these captures.

1. Open [production Explore](https://pawlocal.alanlima.cloud/), then click **Hiking**. The frontend returns the normal **0 places / No spots on this search** empty state, consistent with the category's healthy baseline. This is not the outage error screen.

![Later frontend follow-up: Hiking is a healthy empty state](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/34-rollback-followup-hiking.jpg)

2. Click **Clear all filters**, then **Dog parks**. The frontend shows **17 places**, including Baringa Dog Park.

![Later frontend follow-up: Dog parks returns 17 places](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/35-rollback-followup-dog-parks.jpg)

3. Open **Baringa Dog Park** from its card. The real place-detail page shows its name, address, description and dog-access information.

![Later frontend follow-up: Baringa Dog Park detail](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/incident-drill-2026-10-25-02/36-rollback-followup-place-detail.jpg)

The [earlier five-step frontend follow-up](Incident-drill-2026-10-25-02#frontend-user-journey--post-recovery-follow-up) also records name search. Neither screenshot set fills the historical outage-to-recovery browser evidence gap. Application rollback does not prove DSQL data/schema restore, infrastructure recovery or disabled incident-policy enforcement.


