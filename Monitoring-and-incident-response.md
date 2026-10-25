> **Dated design and rollout history.** Planning/readiness statements below describe their 23–24 October 2026 snapshots. For the later observed test, interventions and limits, see [Scenario Evidence](Scenario-Evidence) and [25 October incident-response results](Incident-response-test-2026-10-25). These observations do not silently replace the canonical repository policy.

> Planning publication, 23 October 2026. Canonical specification: [repository source](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/plans/monitoring-implementation.md). Live acceptance remains tracked in #59 and #42.

> **Current priority: development telemetry integration, without alerts.** [Owner request and rollout](https://github.com/alanlima/pawlocal/issues/225#issuecomment-6361626364). The owner also [approved the later full-loop G2 sequence](https://github.com/alanlima/pawlocal/issues/229#issuecomment-6361966640): separately reviewed production monitoring setup precedes the development-origin full-loop demonstration; production-origin incidents stay disabled until G2 passes. Canonical sequence/diagram synchronization is queued behind the dev rollout.

# Monitoring integration — implementation plan

**Status: owner-authorized documentation and non-live implementation; no provisioning or production activation implied.** Baselines [#59](https://github.com/alanlima/pawlocal/issues/59) and [#42](https://github.com/alanlima/pawlocal/issues/42). The ten linked packages below are the delivery sequence. [#239](https://github.com/alanlima/pawlocal/issues/239) / [DEC-012](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/decisions.md#dec-012--fully-unattended-incident-remediation-mvp) amend the MVP to fully automatic incident merge and production recovery; the optional human-approval switch is deferred. Read [hosted observability](Hosted-observability), [incident responder](Incident-responder) and [DEC-011](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/decisions.md#dec-011--hosted-observability-and-minimal-cloud-incident-responder).

## Baseline and activation gates

The agreed design is direct FastAPI OTLP and React Faro to Grafana Cloud Free, optional queried CloudWatch, then signed webhook → one Lambda Function URL → fixed GitHub-hosted Codex workflow. Stale open #43 does not establish readiness; reconcile actual release/persistence/protected-gate evidence in P0. PR #182 remains an unmerged stage-renumber proposal. Issue identities and the milestones here govern this work without silently adopting conflicting stage text.

Non-live implementation, mocks and schema work are authorized. Affected live activation/acceptance requires reviewed #59 direct Faro and #42 independent accepted-dispatch/204 amendments, current readiness, privacy/isolation/cost review, verified identities, reviewed exact saved plans and explicit owner apply approval. G1 accepts development monitoring; G2 accepts automatic development repair. Production telemetry/read access, credentials, budgets and billable provisioning need one-time setup authorization. Once activated, the allowlisted incident path has no human merge, apply or production-promotion approval. Current CodeOwner/Environment reviewers remain activation blockers until the reviewed machine path is ready and setup changes are applied. No issue status or green skipped deployment establishes acceptance.

## Ten packages, sequence and dependencies

**Blocking protection prerequisite:** [#245](https://github.com/alanlima/pawlocal/issues/245), owned by Platform with independent review, implements [ordinary approval preservation](Incident-responder#preserving-ordinary-approvals-245) before #223/#228 activation. Required App-bound change authorization distinguishes immutable incident proof from ordinary owner-approved PRs; every shared AWS/production entrypoint independently gates credentials and execution. Inventory direct/reusable/manual routes, reject forged/changed/reused proofs, and retain bootstrap/destroy/setup approval. Do not remove current CodeOwner/Environment reviewers until the replacement is implemented and verified. This is additional activation work, not a claim that a gate or App permission is already configured.

| ID / issue | Parent | Deliverable / accountable owner | Depends on | Exit evidence |
|---|---|---|---|---|
| P0 [#222](https://github.com/alanlima/pawlocal/issues/222) | #59 | Specifications, baseline, diagrams and readiness / orchestrator + owner | Existing evidence and selected design | Reviewed specs/config source contract, issue amendments and recorded live-readiness gates; implementation completion not claimed |
| P1 [#223](https://github.com/alanlima/pawlocal/issues/223) | #59 | Configuration reconciliation and trust setup / platform + reviewer | P0 + [#237](https://github.com/alanlima/pawlocal/issues/237) / merged [#238](https://github.com/alanlima/pawlocal/pull/238) public-tag reader prerequisite | Exact SSM sources/minimal mappings/inventory/consumers; explicit on-call target allowlist; reviewed roles/KMS/token authority; approved secret-source setup handoff; main-only unattended job/credential boundaries and one-time protection setup |
| P2 [#224](https://github.com/alanlima/pawlocal/issues/224) | #59 | Reproducible Grafana setup / platform | P0 | Approved account/region/Free quotas/data residency; source-controlled provisioning, hosted Faro/OTLP settings and scoped credentials; no UI-only source of truth |
| P3 [#225](https://github.com/alanlima/pawlocal/issues/225) | #59 | Direct development telemetry and release contract / frontend + backend + platform | P1 + P2 | Correlated redacted journey, bounded async backend export, Faro public collector URL, exact runtime SSM token loading/rotation; coherent enabled/disabled manifests/build/workflow/runtime evidence |
| P4 [#226](https://github.com/alanlima/pawlocal/issues/226) | #59 | Six dashboards, synthetic alert and G1 / platform + independent reviewer + owner | P3 | Usable templates, bounded usage/privacy/isolation, firing/resolved/no-data and disabled/outage/recovery demonstration against exact development release; G1 accepted |
| P5 [#227](https://github.com/alanlima/pawlocal/issues/227) | #42 | Minimal Lambda intake / backend + platform | P1; G1 before live wiring | Raw-body HMAC/timestamp/schema/limits/allowlists, fixed dispatch, 204 only after acceptance, non-2xx failure; reviewed plan and approved apply; documented weaker delivery boundary |
| P6 [#228](https://github.com/alanlima/pawlocal/issues/228) | #42 | Trusted GitHub fixer/reviewer/publisher/merger/promoter / platform + engineer owners | P1 + P5 input schema + #239 contract | Pinned Action/CLI and approved model profile, monthly admission quota with token/cost reservation, two independent model calls, one attempt/active run, 20-minute admission-to-PR deadline, separate proposed 60-minute CI/release/recovery deadline, trusted incident lease/freshness, bound review verdict, real candidate CI, isolated publisher/merge/promoter jobs; denied authority tests |
| P7 [#229](https://github.com/alanlima/pawlocal/issues/229) | #42 | Development repair demonstration and G2 / integration owner + reviewer + owner | P4 + P5 + P6 | Automatic alert → triage/test/fix/fresh review/PR → real CI → trusted automatic squash merge → exact verified development release and recovery; duplicate/lost/cancelled/stale/timeout/escalation cases; G2 accepted |
| P8 [#230](https://github.com/alanlima/pawlocal/issues/230) | #59 | Production monitoring / platform + owner | P4/G1 + separate production approvals | Matching configuration, approved saved plan/apply, six dashboards, isolation/usage/privacy/rotation/fail-open smoke evidence; #59 closes only on full acceptance |
| P9 [#231](https://github.com/alanlima/pawlocal/issues/231) | #42 | Production triage and automatic recovery / platform + independent reviewer | P7/G2 + P8 | One-time production read/budget setup; fully automatic alert-origin application fix, exact development-verified SHA/digest dispatch, release-only Terraform and production recovery observation/audit; no runtime human gate |

The owner-requested #237/#238 public-tag reader refactor precedes #233. Its code merge authorizes no live tag/IAM rollout. Reconciliation now copies one reviewed YAML mapping and warns/skips actual missing sources/targets; release consumers separately require their inputs. Under ABAC an absent key or authorization tag may produce AccessDenied instead of ParameterNotFound. That must be verified under the exact live role; genuine AccessDenied remains an error, with no added metadata enumeration or silent skip.

P8 can run alongside development responder work after G1. P5/P6 use mocks and fixed schemas before live wiring; the P5 schema must be agreed before P6 integration. P9 has two distinct milestones: enable production-origin triage only with explicit read/budget authorization, and demonstrate automatic exact-release promotion and recovery. An already reviewed development fix can exercise promotion before production-origin agent runs are enabled; an end-to-end production-alert demonstration requires that triage milestone first.

![Implementation sequence and gates](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/stage5-monitoring-implementation-sequence.png?v=48277024a7bddbda5fd443522c38c478479df7a2)

[Editable SVG](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/images/monitoring/stage5-monitoring-implementation-sequence.svg)

```mermaid
flowchart TD
    P0["P0 #222 Specs + readiness"] --> P1["P1 #223 Configuration + trust"]
    P0 --> P2["P2 #224 Grafana provisioning"]
    P1 --> P3["P3 #225 Direct development telemetry"]
    P2 --> P3
    P3 --> P4["P4 #226 Dashboards + alert / G1"]
    P1 --> P5["P5 #227 Lambda intake"]
    S239["#239 Unattended runtime contract"] --> P6
    P1 --> P6["P6 #228 GitHub agents + publisher"]
    P5 --> P6
    P4 --> P7["P7 #229 Development repair / G2"]
    P5 --> P7
    P6 --> P7
    P4 --> P8["P8 #230 Production monitoring"]
    P7 --> P9["P9 #231 Automatic production recovery"]
    P8 --> P9
```

## Parallel work and merge/apply order

1. P0 makes the agreed choices reviewable and reconciles live readiness; it does not halt authorized mocks because #43 is open. P1/P2 proceed concurrently once their contracts are reviewed. P5 schema design and P6 mock job work can proceed without live credentials.
2. Identity changes are independently reviewed/merged, then the owner approves the exact saved bootstrap plan before environment resources need new rights. Existing bootstrap/development/production ownership stays intact; no fourth state or manual state edits.
3. P3 integrates settings, runtime direct export and browser Faro in a verifiable development release. P4 proves all six dashboards and the safe alert; G1 blocks live responder wiring. Disabled mode stays functional.
4. P5/P6 integrate against fixed schemas; P7 demonstrates development-only synthetic incidents and G2. A trusted broker binds fresh review to candidate SHA/tree; real CI and normal branch rules gate automatic squash merge. P8 can proceed after G1 with separate production monitoring approval.
5. P9 requires G2 and production monitoring acceptance. Production-origin telemetry reads/run budgets are explicitly approved; trusted jobs automatically promote the exact verified development release through fixed existing workflows; model jobs hold no deployment or merge credentials.

Critical path for a production alert to yield a deployed fix: P0 → P1/P2 → P3 → P4/G1 → P5/P6 integration → P7/G2 → P9, with P8 a parallel prerequisite. Estimates wait for account/API access, signing, privacy, direct-export and trusted-publication feasibility evidence.

## Configuration and source lifecycle

P1 implements the [exact source/destination contract](Hosted-observability#exact-planned-ssm-source-and-destination-contract). Change producers, `ops/configuration/parameter-mapping.yaml`, inventory and consumers together. Keep six minimal mapping fields only. Add only `oncall-development` / `oncall-production` to the currently restrictive target validator, establish protected main-only targets first, verify token/reader authority and negative tests. The single YAML copier warns and skips missing sources or destination Environments; genuine permission errors fail. Public reader admission uses the three #237 authorization tags. Required enabled/disabled configuration checks belong to the consuming release or responder workflow.

Terraform publishes non-secret Strings; exact runtime SSM SecureStrings remain outside Terraform payloads. P1 records the narrowly approved owner creation/population/rotation procedure, not implied authorization. Backend reads exact OTLP token; Lambda exact HMAC/dispatch key. Query-token synchronization into `PAWLOCAL_GRAFANA_QUERY_TOKEN` is a later proposal, absent from the active YAML and public reader grant. It requires separately reviewed exact-source/KMS authority and a secret lifecycle before use; then verify successful encrypted GitHub secret API write, never plaintext read-back. OpenAI/publisher keys remain protected GitHub secrets outside synchronization.

P2 source-controls Grafana provisioning and returns actual stack/OTLP/instance/Faro settings. P3 coordinates module runtime flags, fullstack/prod/Terraform workflow forced-off checks, frontend release config/validation, release/evidence schemas, Python metadata validator and Lightsail evidence. Keep actual telemetry mode and immutable release identity coherent; do not disable unrelated eligibility checks.

## Validation, failure and lifecycle evidence

P5 tests exact raw-body HMAC/timestamp, base64 request handling, malformed/oversized/foreign payload denial, fixed repo/workflow/main restriction, missing GitHub acceptance and observed retry. A lost response may duplicate a dispatch; accepted dispatch is neither durable AWS recording nor completed work. The scope/status/OpenAPI-host amendment is required before affected live activation/acceptance.

P6 uses one global `pawlocal-oncall-global-quota` workflow group across both environments, `queue: max` and `cancel-in-progress: false`, with a per-incident/environment lease retained through release/recovery. Verify bounded queue behavior. Trusted preflight checks current alert state and issue/PR generation markers (environment/fingerprint/startsAt), including closed outcomes, and claims the attempt before model use. Concurrency is not deduplication or exactly-once persistence. Test stale firing after resolved, grouped alerts, duplicate/lost acknowledgements, cancellation and queue overflow; owner inspection/replay is the recovery path.

Reproduce against affected deployed SHA, fix on trusted current main and report release lag if already fixed. Bind patch/base/candidate/report hashes and independently rerun tests; invalidate review when inputs change. The credential-bearing publisher validates deterministic evidence and never executes candidate scripts or trusts a model assertion that tests passed. Fixes exclude workflows, IAM/auth/security policy, secrets, infrastructure and data repair.

Model, reasoning effort and service tier remain pending selection. Both independent calls require an explicitly approved protected model/rate profile and separately funded API project; no hardcoded default or numeric spend allowance is approved. One attempt per incident generation; one active remediation per environment. Propagate a trusted absolute 20-minute deadline from admission across preflight/model/tests/review/publishing and inter-job scheduling. Initial queue waiting is excluded. Per-job 20 minutes is insufficient. After trusted PR publication, one proposed 60-minute absolute deadline covers machine CI, squash merge, development, exact production dispatch and recovery; no extra model attempt/envelope is introduced. Keep the incident lease through both phases. Start no new mutation after deadline; reconcile bounded in-flight Terraform outcomes without blindly interrupting apply, escalating any unknown result. Rejected/timed-out work escalates; no automatic fix/retry loop. No monthly spend amount is approved here. Admission remains disabled until the owner approves a model/rate profile, monthly quota and token/cost bounds.

P7 proves success plus low-confidence escalation, failed tests/review, unavailable provider, timeout, dedupe and stale-state safety. P8/P9 verify privacy/authorization, automatic trusted promotion and denied model access to production deployment tools. Recovery requires actual release identity, original regression, healthy external journey, resolved alert and observation window. Failed or uncertain production smoke stops new mutations and records escalation under #44; no approval-wait state, production fault, infrastructure rollback or data repair is introduced.

## Completion boundaries

Each package records linked issue/PR, tested commit, real checks and independent review. Provisioning additionally records reviewed exact saved plan and approved apply; green/skipped workflows are not deployment evidence. G1/G2 acceptance and one-time production activation/provisioning authorization are recorded separately from unattended runtime. #239 closes only after canonical docs, amended issues and Wiki are synchronized. This amendment records the #239 runtime contract and updates #222 documentation; it does not close #59/#42 or claim live monitoring/responder availability.

## Proposed secret lifecycle prerequisite (#241)

P1 source population remains blocked on [#241 / DEC-013](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/specs/monitoring-secret-lifecycle.md). The proposed setup-only handoff uses an isolated owner runner, ephemeral write-only values, exact maintenance reads and public write revisions in the existing application states. Local provider proof does not approve decrypted plan/apply access, the secure runner, source population or billable operations. Review and implement this prerequisite before enabling #225/#227/#228 consumers; the public YAML copier remains public-only, warns/skips missing values, and does not synchronize the query token. Runtime automatic-remediation policy is unchanged.


## Published diagrams

![End-to-end architecture](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/stage5-monitoring-cloud-agent.png?v=48277024a7bddbda5fd443522c38c478479df7a2)

![Incident lifecycle](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/stage5-monitoring-agent-lifecycle.png?v=48277024a7bddbda5fd443522c38c478479df7a2)

## Frontend-first connection

The owner approved separating frontend and backend telemetry. [PR #257](https://github.com/alanlima/pawlocal/pull/257) implements an independent public frontend flag, compatible release metadata and served-browser verification. Independent review, six actual Chromium/Faro SDK cases and all 12 runnable hosted checks passed; #257 squash-merged as da53d7c. Backend export and alerts stay disabled for the first DEV browser launch. The exact independently reviewed [IAM plan39944624419](https://github.com/alanlima/pawlocal/actions/runs/39944624419) completed through Terraform: four public-key read/tag policy updates only. The [DEV plan39946246390](https://github.com/alanlima/pawlocal/actions/runs/39946246390) was cancelled before apply after exposing an unnecessary backend restart alongside five missing public settings. [PR #259](https://github.com/alanlima/pawlocal/pull/259) removes that incidental restart; independent review passed and hosted CI is running. A fresh plan must prove the live backend stays unchanged before public seeding and an enabled frontend release. Actual Grafana ingestion remains unverified. The owner closed #225; that status does not establish its pending live acceptance criteria. [Operational sequence](https://github.com/alanlima/pawlocal/blob/da53d7cbe9b02dad56260709f735632577b68fb1/docs/hosted-telemetry-operations.md#frontend-first-development-rollout).

## First-release goal completion — 24 October 2026

The First-Release Grafana integration goal has been achieved and live-verified:
1. **Frontend Telemetry in DEV:** Enabled and verified in Grafana Cloud (`pawlocal-frontend-browser`) via Faro collector.
2. **Backend Telemetry Configuration:** Automated via Grafana Terraform discovery ([PR #260](https://github.com/alanlima/pawlocal/pull/260), [#261](https://github.com/alanlima/pawlocal/pull/261), [#262](https://github.com/alanlima/pawlocal/pull/262)) with protected OTLP credentials in AWS SSM.
3. **Backend Deployment & Correlation in DEV:** Deployed in run [39975188849](https://github.com/alanlima/pawlocal/actions/runs/39975188849). Verified Prometheus metrics (`http_requests_total`), Loki structured logs (`job=pawlocal-backend`), Tempo traces, and W3C `traceparent` correlation (`00-<trace_id>-...`) linking browser requests to FastAPI handlers and Aurora DSQL database queries.
4. **Terraform-Managed Segmented Dashboards:** [Issue #263](https://github.com/alanlima/pawlocal/issues/263) / [PR #264](https://github.com/alanlima/pawlocal/pull/264) squash-merged to `main` as [`a8c57e5`](https://github.com/alanlima/pawlocal/commit/a8c57e5f7cac4f6d9a99b94800bb037d7414a783). Applied via Terraform in runs [40001485968](https://github.com/alanlima/pawlocal/actions/runs/40001485968) and [40004000144](https://github.com/alanlima/pawlocal/actions/runs/40004000144):
   - Dedicated folder: `pawlocal-development`
   - Six segmented dashboards provisioned with `overwrite = false` and parameterized datasource UIDs:
     - `pawlocal-development-journey` (PawLocal Development - Journey)
     - `pawlocal-development-application` (PawLocal Development - Application)
     - `pawlocal-development-dependencies` (PawLocal Development - Dependencies)
     - `pawlocal-development-releases` (PawLocal Development - Releases)
     - `pawlocal-development-telemetry` (PawLocal Development - Telemetry)
     - `pawlocal-development-incidents` (PawLocal Development - Incidents)
   - Strict PROD isolation: All PromQL, LogQL, and Tempo queries filter by `environment="${environment}"`. Automated tests (`dashboards.tftest.hcl`) prove PROD queries contain zero `"development"` data.
5. **Status & Deferrals:** Alerts remain disabled. Production telemetry deployment and webhook-triggered on-call agent (#42 / #248 / #245) remain deferred to subsequent stages.

## Production telemetry and on-call infrastructure delivery — 24 October 2026

The implementation and live verification of Items 5 and 6, along with AWS receiver deployment and negative testing (Item 7), have achieved the following verified milestones:

### 1. Production telemetry and dashboards complete (Item 5)
- **Live Promotion to PROD:** Development-verified release [`0f5722c`](https://github.com/alanlima/pawlocal/commit/0f5722c9b417fc224176f6ba04b9d367f4a43cfc) promoted to production via approved workflows [`build-and-publish.yml`](https://github.com/alanlima/pawlocal/actions/runs/40049405624) and [`terraform-environment.yml`](https://github.com/alanlima/pawlocal/actions/runs/40049755265).
- **Live Domains Verified:**
  - Frontend: `https://pawlocal.alanlima.cloud`
  - Backend API: `https://api.alanlima.cloud/health`
- **Signal Correlation:** Verified live place-discovery journey: Browser Faro → FastAPI API (`http_requests_total`, `/api/v1/places`) → Aurora DSQL persistence (`pawlocal-backend` job in Loki, Tempo traces with W3C `traceparent` propagation).
- **Segmented PROD Dashboards:** Six production dashboards provisioned under dedicated folder `pawlocal-production` (`pawlocal-production-journey`, `application`, `dependencies`, `releases`, `telemetry`, `incidents`). Strict isolation verified: PROD queries return only production data; DEV queries return only development data.
- **Resource & Quota Verification:** Grafana Free-tier limits verified (well below 10k series, 50 GB logs/traces, 50k sessions).

### 2. Complete agentic on-call implementation (Item 6)
- **#248 (Core Incident Responder):** Squash-merged to `main` as [`503d491`](https://github.com/alanlima/pawlocal/commit/503d49117fe45209c13ee24dffbc5e1837b01b22) with expanded frontend & backend repair coverage across allowlisted paths.
- **#245 (Change Authorization Architecture):** Squash-merged to `main` as [`0f5722c`](https://github.com/alanlima/pawlocal/commit/0f5722c9b417fc224176f6ba04b9d367f4a43cfc). Ordinary PRs strictly require human approval via `ordinary-change-approval` environment, while authentic incident PRs pass via cryptographic candidate SHA/tree/hash verification and publisher App status checks.
- **Quota Ledger & Emergency Stop:** [Issue #269](https://github.com/alanlima/pawlocal/issues/269) (`PawLocal On-Call Quota & Emergency Stop Ledger`) established as live owner stop control.

### 3. Receiver deployment and failure testing (Item 7 / 8)
- **AWS Lambda Function URLs Active:**
  - DEV: `https://5s2wsb24qnp5ij2tuczve3oo3y0rhmya.lambda-url.ap-southeast-2.on.aws/`
  - PROD: `https://v63rlxclspoxnb5bqqzad73z7y0vssav.lambda-url.ap-southeast-2.on.aws/`
- **Secrets Configured in SSM:**
  - `/pawlocal/{development,production}/secrets/grafana/webhook-hmac`
  - `/pawlocal/{development,production}/secrets/oncall/dispatch-app-private-key`
- **Live Failure Tests (Fail-Closed Evidence):**
  - **401 Unauthorized:** Unsigned requests rejected on both DEV and PROD endpoints (`{"error":"invalid_signature"}`).
  - **403 Forbidden:** Signed payloads with unauthorized service rejected (`{"error":"alert_not_allowed"}`).
  - **502 Bad Gateway:** Valid signed payloads parse alert, mint authentic RSA JWT, and fail closed on downstream GitHub App dispatch due to pending App registration (`{"error":"github_app_unavailable"}`).
  - **Missing OpenAI Key:** Verified `job.py` raises `Denied('protected API key missing')`, failing closed without launching processes or spending tokens.
- **Automated Test Suite:** 125 incident CI tests passing (`pytest tests/ci/ -k incident`).

## Implementation delivery status

As of 23 October 2026, implementation and live acceptance remain separate. DEV Grafana folder/Faro setup and the exact approved public-key IAM update have completed. Browser/backend signal ingestion, alerts and incident automation are not live; no model spending is authorized by this status.

| Change | Delivery | Live status |
|---|---|---|
| Specifications and plan | [PR #232](https://github.com/alanlima/pawlocal/pull/232) | Squash-merged as c07b4dd after final independent review and owner approval |
| Unattended MVP amendment | [PR #240](https://github.com/alanlima/pawlocal/pull/240) / [issue #239](https://github.com/alanlima/pawlocal/issues/239) | Squash-merged as ee74babe after independent review and passing CI; ordinary approval and incident-only authorization are specified, with #245 implementation and one-time setup pending |
| Authorization diagrams | [PR #247](https://github.com/alanlima/pawlocal/pull/247) | Squash-merged as 948286d after independent review, repository review with no findings and passing security check. Three reviewed SVGs and tablet PNGs published; gates remain proposed; subsequent owner-approved full-loop sequencing is queued for diagram synchronization |
| Tag-based public SSM reader | [PR #238](https://github.com/alanlima/pawlocal/pull/238) / [issue #237](https://github.com/alanlima/pawlocal/issues/237) | Squash-merged as 3c84cce after owner approval; ordered live tag/IAM rollout pending |
| Configuration reconciliation | [PR #233](https://github.com/alanlima/pawlocal/pull/233) | Squash-merged as 4bc22c9 after owner approval, independent review and passing CI; live acceptance pending |
| Grafana folder/Faro provisioning | [PR #234](https://github.com/alanlima/pawlocal/pull/234) | Squash-merged as d0f0ef3 after owner approval, independent review and passing CI; DEV folder and Faro app subsequently created/read back in run39936391965 after independent exact-plan review. Alerts/production remain disabled |
| Signed Lambda intake | [PR #235](https://github.com/alanlima/pawlocal/pull/235) | Squash-merged as ef639c1 after owner approval, independent review and passing CI; live IAM/App/resource setup pending |
| Dashboards and synthetic journey | [PR #236](https://github.com/alanlima/pawlocal/pull/236) | Squash-merged as 2845994; development G1 acceptance remains pending |
| Direct telemetry | [PR #242](https://github.com/alanlima/pawlocal/pull/242) | Squash-merged as 88f796d after independent review, addressed metric finding and passing CI; live ingestion/privacy evidence pending |
| Read-only credential checker | [PR #244](https://github.com/alanlima/pawlocal/pull/244) / [PR #246](https://github.com/alanlima/pawlocal/pull/246) | Squash-merged as e8854b9 / 7246ed1; actual rerun attempt 2 passes all eight capabilities, including both Synthetic Monitoring reads |
| DEV-only folder/Faro launcher and token pointer | [PR #249](https://github.com/alanlima/pawlocal/pull/249) / [PR #250](https://github.com/alanlima/pawlocal/pull/250) | Squash-merged as a35329f / 1a0593a after independent review and passing CI. No telemetry enabled yet. [PR #251](https://github.com/alanlima/pawlocal/pull/251) also merged as bbf99cf after independent review and five passing checks. Read-only discovery 39935737623 verified all three application datasources; plan 39936093236 proposed only the DEV folder and Faro app; apply39936391965 succeeded and independently verified the exact two entities and public collector. Scoped IAM/source setup and a fresh enabled DEV release remain outstanding |
| Secret lifecycle proposal and provider proof | [PR #243](https://github.com/alanlima/pawlocal/pull/243) | Squash-merged as 6b15923 after logging correction, independent review and all nine CI checks; source creation/rotation implementation and setup remain pending |

The designated #241 Platform owner has published [PR #252](https://github.com/alanlima/pawlocal/pull/252), an isolated default-off DEV source module/helper. Independent review found and verified the correction for a historical-version lookup gap; author provider tests and independent focused tests pass. All hosted checks and repository review passed; #252 squash-merged as8ad515e. The protected carrier, exact IAM/source plans and actual ingestion remain outstanding. No live source setup is complete.

The agent workflow ([#228](https://github.com/alanlima/pawlocal/issues/228)) remains in implementation. The designated Platform Engineer owns code; a separate Reviewer assesses it; the Orchestrator coordinates acceptance and merges. Reviewed work includes separately scoped Administration-read proof, immutable phase receipts, development/production recovery observations, live stop controls, outcome finalization and corrected runner command policy. PR #248 has passing hosted checks and reviewed dispatch/lint corrections; the owner-requested broader backend/frontend repair-file coverage remains outstanding and is secondary to the DEV rollout. Recovery allows bounded telemetry/alert settling before a full sustained healthy window within the same machine deadline. Regression during that window escalates without restarting it. Real Grafana response fixtures now cover retained healthy Normal instances and exact metrics datasource binding; offline tests do not prove hosted acceptance.

Reconciliation uses one YAML manifest: copy available values; warn and skip actual missing sources. Tag-based authorization may return AccessDenied for an absent resource; this remains an explicit live-verification/design limitation, and access errors are not disguised as absence. Required build/release checks remain outside the synchronizer. Merged [PR #243](https://github.com/alanlima/pawlocal/pull/243) / [#241](https://github.com/alanlima/pawlocal/issues/241) records a proposed Terraform-owned, state-free secret lifecycle. The proposal is not live implementation or source/permission setup approval. No live secret setup is complete. Development recovery (#229) and production work (#230/#231) remain outstanding. The owner has explicitly approved configuring and separately authorizing production monitoring before the development-origin full-loop G2 demonstration. Production-origin incidents remain disabled until G2 passes. Source and diagram synchronization for this new decision is queued behind the DEV telemetry rollout.

The four required Grafana repository secret names are present. The actual [read-only rerun, attempt 2](https://github.com/alanlima/pawlocal/actions/runs/39922262705/attempts/2), passed all eight checks: Cloud stack/connections, Faro applications, stack folders/datasources, query-token self-permissions and Synthetic probe/check reads. This resolves the earlier Synthetic HTTP 403 access blocker. No response bodies or token values are exposed. Write scopes, actual signal authorization and ingestion remain unverified; the current DEV rollout does not configure synthetic checks or alerts.

[Issue #245](https://github.com/alanlima/pawlocal/issues/245), assigned to the Platform Engineer with separate Reviewer assessment, blocks unattended activation until ordinary human approval and incident-only machine authorization are both enforceable. The required status must be bound to a distinct trusted App issuer, not merely a forgeable shared Actions context. Shared production/infrastructure entrypoints must deny unauthorized paths before obtaining AWS credentials. No live protected-setting change has occurred. Independently reviewed obsolete proposals #182, #201, #134 and #74 were closed without merging; their parent delivery issues were not closed as a consequence.

The selected design uses one shared Grafana Cloud stack with Free limits for both environments. [Read-only account verification](https://github.com/alanlima/pawlocal/issues/224#issuecomment-6361247023) confirms **Cloud Free is the current plan**, alongside a temporary unlimited trial with 10 days remaining. Its displayed Free allowances match the draft: 10k active metric series; 50 GB each for logs/traces; 14-day retention; 50k frontend sessions; 100k API and 10k browser synthetic executions. These are shared limits, not an allowance per environment. Actual account identifiers, stack URLs and regional connection values belong to deployment configuration. Current usage, scoped credentials, privacy/isolation and live acceptance remain pending. Trial-only allowances are not an approved operating limit.

The MVP has no runtime human approval: trusted automatic squash merge follows fresh review and real candidate CI; production promotion selects the exact development-verified release automatically. The optional human-approval switch is deferred. Initial credentials, budget/model selection, privacy setup and billable provisioning remain separate setup decisions. Existing human CodeOwner and production Environment reviewer requirements must be replaced by the reviewed machine gates before activation; no live settings have changed.

Editable SVG sources remain in the repository; PNG previews are published here for tablet viewing. [Source and icon attribution](https://github.com/alanlima/pawlocal/blob/48277024a7bddbda5fd443522c38c478479df7a2/docs/images/monitoring/README.md).

## Live Verification & Production Acceptance — 24 October 2026

Production telemetry and hosted observability have been fully provisioned and verified live:

1. **Grafana Production Setup Launcher (PR #268 / Issue #230):**
   - Implemented `.github/workflows/grafana-production-setup.yml` targeting protected environment `production-apply`.
   - Python provisioner module `observability/grafana/cloud/production_setup.py` reconciled folder `pawlocal-production` and Faro application `pawlocal-production` in Grafana Cloud via [run 40044007413](https://github.com/alanlima/pawlocal/actions/runs/40044007413).
2. **Infrastructure Convergence (Run 40044205254):**
   - Applied production Terraform state via `terraform-environment.yml` (`environment: production`, `phase: converge`).
   - Provisioned all six custom Grafana dashboards under folder `pawlocal-production`:
     - `pawlocal-production-journey`
     - `pawlocal-production-application`
     - `pawlocal-production-dependencies`
     - `pawlocal-production-releases`
     - `pawlocal-production-telemetry`
     - `pawlocal-production-incidents`
   - Provisioned SSM configuration parameters: `/pawlocal/production/config/grafana/stack-url`, `otlp-endpoint`, `otlp-instance-id`, and `faro-collector-url`.
3. **Production Release Promotion (Run 40044690011):**
   - Promoted release verified in development (commit `0f5722c`, image `ghcr.io/alanlima/pawlocal-api@sha256:a429659...`) via `deploy-production.yml`.
   - Strict release plan guards verified and passed; frontend built with live production Faro collector URL.
   - Production verification and served OAuth configuration smoke checks passed cleanly.
4. **Live User Discovery Journey:**
   - Validated live production endpoints: `https://api.alanlima.cloud/health` (HTTP 200, `telemetry_enabled: true`) and `https://pawlocal.alanlima.cloud` (HTTP 200).
   - Executed live `Search -> API -> Aurora DSQL -> Place details` journey with W3C `traceparent` propagation; retrieved place details (`Baringa Dog Park`) with correlated backend spans and database queries.
5. **Environment Isolation & Privacy:**
   - Constant `environment="production"` query filter baked into all production dashboard templates, ensuring 0 development telemetry leaks into production dashboards.
   - Read-only Grafana metadata checks verified in [run 40045349569](https://github.com/alanlima/pawlocal/actions/runs/40045349569) (all 6 access checks PASS).
   - Source-side privacy preserved (no PII or credentials traced or logged); metrics and log volumes confirmed within shared Grafana Free-tier quotas.
