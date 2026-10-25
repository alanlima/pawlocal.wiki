# Application release rollback — steps and evidence

Restore an earlier verified application release using **[Actions → Release · Roll back production](https://github.com/alanlima/pawlocal/actions/workflows/release-rollback-production.yml)**. The operator chooses a release strategy; the workflow resolves the commit and immutable backend image together. No SHA or image digest input is required.

This page covers production application versions. Database/schema/data restoration and infrastructure recovery remain separate under [issue #44](https://github.com/alanlima/pawlocal/issues/44). The retired `rollback-development.yml` does nothing and must not be used for recovery.

## Choose and preview a release

1. Open the action above and click **Run workflow**. Keep **Use workflow from: main**.
2. Choose **Previous verified production release** for the most recent earlier distinct commit/image pair. Repeated deployments of the current pair are ignored. Alternatively choose **Specific production deployment** and enter one historical production deployment ID.
3. Enter a reason, preferably with the incident or issue link.
4. Select **Resolve and show the target without deploying** for a preview, then click **Run workflow**. The resolver has read-only GitHub access and this mode skips the deployment pipeline.
5. Read the **Production rollback selection** summary. It identifies **From** (currently running deployment) and **To** (the historical release to restore), their dates and original verification runs. Resolved commit/image details are available for auditing.

![Actual rollback dispatch form](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/02-action-form.jpg)

**A preview does not reserve a target across dispatches.** Each run resolves current history again. To pin the historical release you inspected, choose **Specific production deployment** for execution and use the preview's To deployment ID. Within the execution run, the selected current deployment and target are revalidated under the shared production lifecycle lock; a stale current deployment stops the run before release mutation.

## Execute and verify

1. Confirm the selected version remains compatible with the current database schema, and reconcile any in-flight or uncertain deployment first. Never blindly cancel a Terraform apply.
2. Dispatch again with the intended choice and reason, leaving the preview checkbox **unchecked**. This executes a production rollback through the existing production pipeline and applicable authorization/Environment requirements.
3. Watch resolution, locked revalidation, verified-development eligibility, configuration reconciliation, Terraform plan, exact saved-plan apply, frontend publication and production verification.
4. The rollback-only strict guard must pass before the saved plan is transferred/applied. It permits the existing application deployment and approved local packaging changes, and rejects unrelated infrastructure changes. The older generic summary may still say its shared MVP ownership enforcement was skipped; the separate **Reject unrelated infrastructure changes in a rollback** step must show success. Do not bypass a failed guard.
5. Require the complete workflow to succeed. Verify `/health` reports the selected image, then use the real production frontend: **Explore → Hiking**, clear filters, select **Dog parks**, open a real place card and check its detail. Also check the originally affected journey and fresh alert state when performing incident recovery.
6. Inspect the new successful deployment record. It retains normal release verification and adds `operation=rollback`, `rollback_from_deployment_id`, `rollback_to_deployment_id` and `rollback_reason`. Failure before verification must not be described as a successful rollback.

**From and To are historical references, not records to overwrite.** A successful rollback creates a new current deployment. From is used to reject a stale execution; To supplies the original verified commit/image. The new record links both, along with its own run and verification evidence.

For CLI use, the same no-hash default preview is:

```powershell
gh workflow run release-rollback-production.yml --repo alanlima/pawlocal --ref main `
  -f target='Previous verified production release' `
  -f reason='Investigate incident: include its link here' `
  -F preview_only=true
```

For execution, use `-F preview_only=false`. A specific selection additionally uses `-f target='Specific production deployment' -f deployment_id=<verified-production-deployment-id>`.

## Eligibility and implementation boundaries

Trusted deployment records must bind the selected commit/image to successful production and matching development evidence, the exact original workflow run/attempt, valid schemas/digests and successful health/database checks. Historical `inactive` status alone does not erase prior success. An incomplete/failed/unknown newest production record blocks the operation; it is not silently replaced by an older success. History lookups are bounded to 1,000 production records, and missing/uncertain evidence requires reconciliation.

**Verified means the recorded checks passed; it does not prove every user journey healthy.** Drill 02's deliberate Hiking fault passed the older unfiltered release smoke, so it appeared as the previous verified release in the initial preview. It was not deployed during this acceptance test. Preview first and use a known healthy specific deployment when needed.

The backend uses the recorded immutable image. The frontend is rebuilt from selected source using current trusted tooling and reconciled production configuration; this is not a stored-archive restore guarantee. Neither database content nor schema is rolled back.

The action reuses `deploy-production.yml` and its lifecycle lock. Rollback history verification lives in `ops/release_evidence.py`; `ops/rollback-production.py` owns selection, summary and stale binding. `ops/incident-response/admission.py` remains exclusive to incident response. Its only rollback compatibility requirement is recognising the trusted rollback workflow as a production deployment producer, so a later incident can validate production after an operator rollback. It does not select or trigger rollbacks. The manual action has no incident admission/quota/control/policy-switch dependency. Manual rollback accepts either explicitly boolean telemetry mode; incident admission retains its enabled-only requirement.

Canonical implementation contracts: [Actions guide](https://github.com/alanlima/pawlocal/blob/main/docs/github-actions.md), [issue #404](https://github.com/alanlima/pawlocal/issues/404), [PR #405](https://github.com/alanlima/pawlocal/pull/405), [neutral rollback validator PR #406](https://github.com/alanlima/pawlocal/pull/406), and [incident ownership correction PR #407](https://github.com/alanlima/pawlocal/pull/407).

## Live acceptance — 25 October 2026

Both choices completed an actual production rollback, with no production fault injection. The final deployment restores the same repaired application release that was running before this test. Times below are UTC; Brisbane is UTC+10.

| Test | Run | From → historical To | Outcome |
|---|---|---|---|
| Default preview | [40187013033](https://github.com/alanlima/pawlocal/actions/runs/40187013033) | 7311410745 → 7311089976 | Successful read-only resolution; deployment skipped. This selected Drill 02's intentional fault, so it was not executed. |
| Specific healthy historical deployment | [40187107726](https://github.com/alanlima/pawlocal/actions/runs/40187107726) | 7311410745 → 7309529404 | Success; new production deployment **7312232445**, created 11:09:12 UTC. |
| Default preview after the first rollback | [40188165314](https://github.com/alanlima/pawlocal/actions/runs/40188165314) | 7312232445 → 7311410745 | Success; deployment skipped; selected the initial repaired release. |
| Default execution returning to initial repaired release | [40188207836](https://github.com/alanlima/pawlocal/actions/runs/40188207836) | 7312232445 → 7311410745 | Success at 11:25:20 UTC; new production deployment **7312403808** created 11:25:16 UTC. |

After the admission correction merged, [final-head read-only run 40189099934](https://github.com/alanlima/pawlocal/actions/runs/40189099934) succeeded on `803886f732fa36a36427684d3448b77f590eb8db`, resolving From **7312403808** to specific historical To **7309529404**. Deployment was skipped. PR #407 changed no rollback workflow or neutral verification logic; its reviewed compatibility tests confirmed subsequent incident admission recognises rollback-produced production records.

Both execution runs passed the rollback-only strict plan guard. Each plan replaced one `aws_lightsail_container_service_deployment_version` and the four approved local packaging resources; neither introduced unrelated infrastructure changes. The exact saved-plan digests were `f7f59c1fdd7ca8d708b8722094dc4edc67fe92fdab7704777c4938bdb95e32a3` (specific execution) and `25d477dd4c81a6cf994b0b078f49f17d5b258f59aaaac05b30b3e83f24f6c935` (default execution).

![Successful specific production rollback](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/04-specific-rollback-success.jpg)

![Successful default rollback and recorded From and To](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/09-default-rollback-success.jpg)

Independent public API checks after each execution confirmed the selected image and HTTP 200 for health, Hiking, all places, Dog parks and a matching real place detail. Hiking returned a valid empty page (`total=0`), general discovery returned 51 places and Dog parks returned 17. The real frontend showed the Hiking empty state, Dog parks listings and Baringa Dog Park details. These are bounded release/journey checks, not a claim of sustained alert recovery or verified telemetry ingestion.

![Hiking works after the specific rollback](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/05-hiking-after-specific-rollback.jpg)

![Hiking works after returning to the repaired release](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/10-hiking-after-return.jpg)

![Dog parks after returning to the repaired release](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/11-dog-parks-after-return.jpg)

![Real place detail after returning to the repaired release](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/application-release-rollback-404/12-detail-after-return.jpg)

Audit records:

- [Specific rollback deployment payload](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/application-release-rollback-404/first-deployment.json) and [independent API checks at 11:11:47 UTC](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/application-release-rollback-404/first-rollback-complete-readback.json).
- [Return rollback deployment payload](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/application-release-rollback-404/return-deployment.json), [successful deployment status](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/application-release-rollback-404/return-deployment-status.json) and [independent API checks at 11:25:49 UTC](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/evidence/application-release-rollback-404/return-complete-readback.json).

The final recorded release is commit `8895b99a549ee0db134cec69bd681618f8db46d7`, backend image `sha256:aee16fdec692955ddd10b6451a97b70b874bbfe7ed36d7b84fdde7ececcbc8eb`. Its new deployment links both historical references and the operator's reason. The original records remain intact.

## Earlier rollback evidence

Drill 02 Attempt 1 previously used the manual commit/image inputs of the production promotion workflow. [Run 40178772174](https://github.com/alanlima/pawlocal/actions/runs/40178772174) completed at 19:07:06 Brisbane, restoring `6d240648…` / `9ae308…`; independent controls at 19:05:06 showed healthy Hiking and general discovery. This is historical operator recovery, separate from Attempt 2's autonomous repair. See [drill 02](Incident-drill-2026-10-25-02) for its timeline and evidence limitations. The new action above replaces the need to assemble those two identifiers manually.
