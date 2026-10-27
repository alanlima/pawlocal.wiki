# AWS teardown and Azure rebuild

> **Draft for owner review — 27 October 2026 (Australia/Brisbane).** This page proposes a rebuild, not a live-data migration. Publishing it authorizes no teardown, provisioning, IAM grant, secret change or deployment. No infrastructure was changed while preparing this page.

## Architecture comparison

![AWS architecture compared with proposed Azure and Neon architecture](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/aws-azure-neon-architecture-2026-10-27.png)

The illustration compares service responsibilities. Its “migration” title describes the provider change only: **the execution plan below destroys the selected AWS application resources and creates fresh Azure/Neon resources, including reseeding the database.** The left side is the documented repository architecture, not a verified live inventory. Each side represents separate development and production environments. Operational/audit services are covered below rather than exhaustively drawn.

## Scope and intended outcome

- Keep AWS Route 53, CloudFront and the AWS identities/state required to manage them. Retain CloudFront TLS dependencies. Decide separately whether existing WAF remains; it is not silently removed.
- Replace S3 frontend hosting with a React/Nginx Container App, Lightsail API hosting with a FastAPI Container App, DSQL with Neon PostgreSQL, and Cognito with Entra External ID for customers.
- Create independent dev/prod Container Apps environments, application resources, runtime identities, configuration and secrets. Create separate Neon projects. Separate Entra external tenants are the proposed isolation model; tenant creation eligibility and billing linkage need validation.
- Initially set each frontend/backend app to **min 0 / max 2**. Later production may use **min 1 / max 2**; dev remains at zero minimum. Maximum replicas is a scaling limit, not a spending cap.
- Recreate the schema and seed from the approved catalogue source. Do not copy the old DSQL database or migrate old reviews/favourites. Validate source permissions and real place/facility/access-rule accuracy.
- Propose fresh Entra registrations rather than migrating Cognito passwords or old user identifiers. Confirm user notification and account-retirement handling before deleting Cognito. Database reseeding alone is not approval of an undocumented identity-retention policy.
- Accept a planned outage for destroy-first execution. This is not a zero-downtime cutover. No old data is assumed recoverable after destruction unless a separately agreed archive exists.

This wiki is the review draft. Before implementation, approve a repository decision and create stage/type-labelled tracking issues with acceptance criteria. Existing architecture, Terraform ownership and release safeguards remain authoritative until amended through their normal review process.

## Target request and release paths

Route 53 resolves the existing site names to CloudFront. Each environment's distribution routes static content to its frontend app and `/api/*` to its backend app. Disable caching for authenticated/personalised API responses and writes; forward the necessary methods, query strings and authentication headers. Configure SPA fallback at the frontend origin and immutable asset caching with a short-lived entry document. Browser sign-in goes directly to Entra's hosted login domain; the API validates access tokens locally against the configured issuer/audience and signing keys.

Azure origins must use HTTPS and reject requests bypassing the approved distribution, using a reviewed origin-validation strategy. A CloudFront origin header is one possible layer; it is not network isolation or end-user authentication. Never publish its secret value or write it to Terraform state. Validate Host/TLS settings, path handling, header propagation and trace context in dev. [CloudFront origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)

Use immutable GHCR image digests for both frontend and backend; Azure Container Registry is not mandatory. GitHub Actions performs CI and artifact publication. Terraform owns Azure resource changes and deployed Container Apps revisions, following PawLocal's infrastructure ownership model. Preserve automatic verified dev release and separate ordinary manual prod promotion of those same image digests. Port and independently verify the incident exception before activation; do not grant a new incident deployment authority by copying flags or labels.

## Monthly cost projection

### Basis and limits

Prices checked on **27 October 2026**. USD, excluding tax, currency conversion, temporary trials/credits and support. Azure application region: Australia East; AWS baseline region: Sydney. Neon region and cloud must be selected and checked for latency/data residency: an Azure application does not make Neon an Azure-hosted database automatically.

These are transparent scenarios, not an AWS invoice, measured PawLocal traffic or a bounded quote. Actual live resource counts, free allowances, log volumes and billing plans were not audited. Retained/shared services can already consume the listed allowances. Cross-cloud egress remains relevant even behind CloudFront.

### AWS baseline: repository-configured hosting

Repository roots specify one **micro dev** API service and one **medium prod** API service, each scale one. The official Lightsail pricing page was opened in Chrome and its container table checked: micro $10/month, medium $40/month, with 500 GB transfer allowance per service. These are container services, not the cheaper similarly sized Lightsail VM bundles. [Lightsail prices](https://aws.amazon.com/lightsail/pricing/)

| Component, dev + prod combined | Scenario amount/month | Assumption |
|---|---:|---|
| Lightsail API containers | $50.00 | $10 dev + $40 prod; continuously provisioned |
| DSQL storage | $0.36 | 1 GB per environment; 1 GB shared free allowance available |
| DSQL activity | $0 / $0.90 / $8.10 | Combined 100k / 200k / 1m DPUs, with 100k shared free DPUs available |
| S3 frontend storage/requests | $0.10 planning allowance | Small build assets and light requests; replace with measured GB/GET/PUT |
| Route 53 | $0.50 | One existing shared public zone, counted in total; CloudFront alias queries free |
| CloudFront | $0 conditional | Pay-as-you-go within remaining shared free allowance; no assumption of automatic flat-rate-plan eligibility |
| Cognito | $0 conditional | Eligible direct/social sign-ins within 10k MAUs; no paid add-ons |
| **Priced component subtotal** | **$50.96 / $51.86 / $59.06** | Corresponding DPU scenarios; operational services additional |
| Operational planning reserve | $5–15 | Modest logs, secrets, state, backups and incidental usage; not a metered quote |
| **Illustrative budget** | **about $56–74** | Across the above DPU/reserve scenarios; exclusions below apply |

Sydney's current DSQL price list was separately queried: **$0.000009/DPU and $0.36/GB-month**. If the shared free storage allowance is exhausted, add $0.36 here; if all free DPUs are consumed elsewhere, add $0.90 to each scenario. API request counts cannot be converted into DPUs without measurement. The browser DSQL page confirmed billing units and allowances; its US-region examples are not used as Sydney rates. [DSQL pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/), [Sydney machine-readable rates](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AuroraDSQL/current/ap-southeast-2/index.json)

[Route 53 pricing](https://aws.amazon.com/route53/pricing/), [CloudFront allowances](https://aws.amazon.com/cloudfront/faqs/) and [Cognito pricing](https://aws.amazon.com/cognito/pricing/) underpin conditional lines. CloudFront pay-as-you-go and flat-rate plans are distinct; verify the actual distribution plan. No free-plan conversion or WAF configuration change is authorized here.

### Target: Container Apps + Neon + Entra + retained AWS edge

Allocate 0.25 vCPU / 0.5 GiB per frontend and 0.5 vCPU / 1 GiB per backend. Four apps across two environments therefore allocate 1.5 vCPU / 3 GiB when all run. Size and limits must be validated against FastAPI/Nginx startup and load before adoption.

Australia East retail meters checked: active CPU **$0.000034/vCPU-second**, memory **$0.000004/GiB-second**, idle CPU **$0.000004/vCPU-second**, requests **$0.40/million above allowance**. The monthly subscription grant is 180k vCPU-seconds, 360k GiB-seconds and 2m requests, shared across both environments and other apps. Zero replicas incur no app compute charge. [Container Apps billing](https://learn.microsoft.com/en-us/azure/container-apps/billing), [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)

| Component, dev + prod combined | Light: each app runs 20 h/month | More active: each app runs 100 h/month |
|---|---:|---:|
| Four Container Apps, active compute | $0 with available grant | $15.12 after grant |
| Neon: two projects | $0 conditional | $0 conditional |
| Entra External ID Basic | $0 conditional | $0 conditional |
| Route 53 shared zone | $0.50 | $0.50 |
| CloudFront + Azure outbound transfer | $0 within remaining allowances | $0 within remaining allowances |
| **Priced subtotal** | **$0.50** | **$15.62** |
| Operational planning reserve | $5–15 | $5–15 |
| **Illustrative budget** | **about $6–16/month** | **about $21–31/month** |

Light compute: `1.5 × 20 × 3600 = 108,000 vCPU-s`; `3 × 20 × 3600 = 216,000 GiB-s`. More active: `540,000 vCPU-s` and `1,080,000 GiB-s`; after grants, `360,000 × 0.000034 + 720,000 × 0.000004 = $15.12`. This deliberately treats running time as active billing. It includes the time spent starting/waiting to scale down, not just time executing requests. Without available grants, those compute examples are **$4.54** and **$22.68**.

Neon Free currently includes **1 GB storage and 100 CU-hours/month per project**, with auto-suspend. Database compute is measured separately from app hours. At 0.25 CU, 100 CU-hours represents 400 running hours; scheduled queries/health checks can prevent sleep. Two isolated projects can each qualify, subject to account limits. Free public transfer is limited and private networking/recovery features differ by plan. [Neon pricing](https://neon.com/pricing)

Entra External ID Basic includes the first **50,000 monthly active users**; SMS and other add-ons are separate. Confirm aggregation/billing linkage across dev/prod external tenants. Use the supplied login domain initially: Microsoft's custom login-domain procedure introduces Azure Front Door and its separate charges. [Entra pricing](https://www.microsoft.com/en-us/security/pricing/microsoft-entra-external-id), [custom login domain](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-custom-url-domain)

Azure internet outbound includes the first 100 GB/month; the next tier from Australia over Microsoft's premium network is $0.12/GB. CloudFront cache hits reduce origin transfer; CloudFront's viewer allowance does not exempt Azure origin egress. [Azure bandwidth](https://azure.microsoft.com/en-us/pricing/details/bandwidth/)

### Later production and optional costs

- With one warm prod frontend/backend at the above sizes, their combined idle compute is about **$23.65/month before grants**, plus active-rate increments and dev usage. If both are continuously active, their compute is about **$82.78/month before grants**. A second replica adds usage when scaling actually occurs; these are billing illustrations, not performance forecasts.
- A continuously awake 0.25 CU Neon endpoint consumes 182.5 CU-hours in 730 hours and exceeds Free. Launch compute at $0.106/CU-hour is about **$19.35/month per such endpoint**, plus storage ($0.35/GB-month), history, transfer and other selected features. Paid allowances must not be assumed to match Free.
- Optional WAF pay-as-you-go example: two ACLs, each with five ordinary rules, costs **$20/month + $0.60/million evaluated requests**, before premium rule groups/features. A shared ACL or eligible CloudFront flat-rate inclusion changes that arithmetic; inspect actual configuration first. [WAF pricing](https://aws.amazon.com/waf/pricing/)
- Domain renewal, paid telemetry, incident-model usage, premium runners, additional platform IP/network resources, Key Vault operations, Terraform backends, restore tests, archives and teardown-month prorating need explicit budget entries. The reserve is not a guarantee these fit. No NAT Gateway, paid registry, Front Door or Container Apps private endpoint is assumed. Private endpoints can introduce an environment management charge. [Container Apps billing](https://learn.microsoft.com/en-us/azure/container-apps/billing)

**Conclusion:** the AWS comparison has a $50 Lightsail floor; the proposed target avoids that floor while sleeping. Azure is not universally cheaper: always-warm compute, paid Neon and optional services change the outcome. Measure bills after seeding and representative traffic, and review before raising production's minimum.

This is a comparison of the configured AWS architecture with the proposed small Azure architecture, **not a throughput-equivalent benchmark**: today's AWS prod allocation is larger than the proposed Azure backend. An independently load-tested AWS alternative using two micro container services would reduce its compute floor from $50 to $20 (subtract $30 from the AWS scenarios), but its 1 GB/shared-CPU size has not been accepted for prod. Likewise, the proposed Azure sizes are estimates until tested. The earlier conversational claim that AWS was necessarily cheaper is superseded by these explicit scale-to-zero scenarios.

## IAM: AWS responsibilities and Azure equivalents

### Three separate access systems

1. **Customer identity:** Cognito today, Entra External ID in the proposal. It authenticates dog owners; application code still decides which records they may change.
2. **Cloud administration and workloads:** AWS IAM today; a workforce Entra tenant, service principals/managed identities and Azure RBAC in the proposal. Customer sign-in must never grant subscription or deployment access.
3. **Database authorization:** DSQL combines IAM connection authority with SQL grants today. Neon has its own project/API credentials and PostgreSQL roles; Azure RBAC is not a Neon database permission.

### Current repository design, not a live entitlement attestation

The [IAM policy design](https://github.com/alanlima/pawlocal/blob/27d99c7e8c2ba3f882471feafe603b6902cd793a/infra/terraform/iam-bootstrap/POLICY_DESIGN.md) defines shared bootstrap ownership of OIDC trust, role identities and boundaries. Matching dev/prod application roots own scoped application policies and attachments.

GitHub plan/apply/publisher/configuration-reader identities are distinct, with environment-qualified trust. Plan access includes state locking and private plan artifacts, not simply a global read-only role. Apply is restricted by both its identity policy and bootstrap-owned boundary. Delegated Cognito/Lambda roles keep their authority separate. Lightsail runtime roles connect only to the matching DSQL resources and SQL grants; the API does not hold infrastructure deployment privileges. A separately scoped account-bootstrap user is a documented existing exception, not a pattern to copy into Azure.

| AWS concept/use | Azure counterpart | Design consequence |
|---|---|---|
| IAM user for human operator | Workforce Entra user | MFA and scoped operator roles; no shared service login |
| IAM role trusted by GitHub OIDC | Entra application/service principal or user-assigned managed identity with federated credential | Short-lived tokens; exact repo/environment subject and audience |
| IAM identity policy | Azure role definition plus scoped role assignment | Define allowed control/data actions and assign at narrow scope |
| Account/resource ownership | Subscription → resource group → resource | Separate dev/prod groups and identities; shared state/bootstrap kept separate |
| Runtime role/service principal | Container App managed identity | Per-environment backend identity; no deployment authority |
| SSM/Secrets Manager | Non-secret configuration plus Key Vault for secrets | Backend reads only its secrets; frontend receives public settings only |
| DSQL IAM authentication | Neon database credential plus SQL role | No assumed automatic Entra/managed-identity sign-in to Neon |
| Cognito user pool | Entra External ID external tenant and app registrations | Separate customer directory from workforce administration |
| CloudTrail/API audit | Azure Activity Log, Entra sign-in/audit logs, service diagnostics | Capture both resource actions and identity changes |
| IAM permissions boundary | No general one-to-one Azure equivalent | Design narrower identities, RBAC, privileged separation and applicable governance |

Azure resource roles and Entra directory roles are different permission systems. A subscription Contributor does not thereby administer the customer directory; directory/Graph privileges do not grant Container Apps deployment. [Azure roles versus Entra roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)

Azure RBAC grants are additive. `NotActions` removes actions from one role definition; it is **not an explicit deny**, and another assignment can grant them. Azure Policy governs supported resource properties/actions, not a universal replacement for IAM boundary semantics. Avoid broad Owner/Contributor assignments that undo custom restrictions. [Role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions), [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview)

### Proposed least-privilege identity layout

| Identity | Allowed scope | Must not receive |
|---|---|---|
| Reviewed bootstrap operator/job | Create scoped identities, federation and required role assignments | Unattended application-release authority through bootstrap credentials |
| Dev/prod plan identity | Matching resource refresh, own backend lock and plan-artifact needs | App deployment, secret reads or role-assignment writes |
| Dev/prod infrastructure apply identity | Exact reviewed environment resources | Cross-environment access or routine authority to grant itself roles |
| Dev/prod release identity | Exact frontend/backend revision/image operations | Identity/role/network changes, database owner credentials |
| Dev/prod backend managed identity | Matching Key Vault secret data access | Infrastructure writes, other environment's vault, directory administration |
| Frontend runtime | Serve public assets | Database credentials or customer-directory admin privileges |
| Schema/seed job | Matching Neon database migration/seed role during controlled job | Runtime-wide DDL privileges or unrestricted cloud rights |
| Entra customer-directory setup identity | Exact separately reviewed app/user-flow configuration | Azure subscription Owner or API runtime access |
| Retained AWS edge plan/apply roles | Required CloudFront/Route 53/TLS and state operations | Old Lightsail/DSQL/Cognito administration after retirement |

The table states required boundaries, not pre-validated custom role JSON. Enumerate provider reads and deployment dependencies, test denied operations, then independently review before assignment. If role-assignment changes are needed, use the separate protected bootstrap path rather than self-escalating the release identity.

GitHub authenticates to Azure with OIDC federation, constrained to the intended repository and protected environment. Preserve the existing customized GitHub subject contract or deliberately migrate it after checking every AWS/Azure consumer; do not paste a default subject string and assume it matches. No long-lived Azure client secret is required for this path. [GitHub-to-Azure OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)

Container Apps managed identity obtains Azure service tokens without a stored application password. Give the backend the minimum Key Vault data access needed; avoid granting the frontend this identity. Fetch the Neon runtime credential through that controlled secret path, use TLS and SQL grants, and give migration/seed jobs a separate credential. Terraform may create vaults and access policy resources, but secret material must be populated through a reviewed secret delivery mechanism that does not place values in state. [Container Apps managed identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity)

### Audit evidence required before production

- Export assignments at subscription/resource-group/resource scope, including inherited grants; check Owner, Contributor, role-assignment-write, managed-identity assignment and vault data-plane privileges. Record sanitized role/action/scope findings rather than public tenant/account identifiers.
- Review federation issuer/audience/subject for every plan/apply/release identity; prove wrong repo, wrong environment and untrusted PR paths cannot obtain deployment authority. Test wrong-environment resource/secret access is denied.
- Inspect workforce and external-tenant directory assignments/Graph permissions separately from Azure RBAC. Confirm customer API audience, issuer, delegated scopes and allowed client, and reject ID tokens as API bearer tokens.
- Retain Azure Activity Log for resource changes; the default platform retention is 90 days, with longer export requiring an explicit retention/cost choice. Directory sign-in/audit log availability and retention depend on tenant licensing; do not assume they share Activity Log retention. [Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log)
- Correlate deployment evidence by GitHub run, immutable digest, environment, plan metadata and resulting revision. Preserve sanitised application traces and database operation templates without tokens, SQL parameters or personal data.
- Record Key Vault access diagnostics and Neon project/database audit capabilities available on the selected plan. Do not claim comprehensive SQL audit coverage on Free without checking. Revoke seed/admin credentials after controlled setup and rehearse rotation.
- Keep the AWS edge's IAM/CloudTrail review and state evidence. Azure federation does not authorize AWS changes; hybrid release jobs require independently scoped authority for each provider.

## PawLocal changes

| Area | Required change |
|---|---|
| Frontend delivery | Build immutable React/Nginx image; SPA fallback, cache headers, health endpoint and environment-specific public config |
| Frontend authentication | Replace Cognito-specific session/token code in `frontend/src/auth/authSession.ts`; use Entra OIDC/PKCE integration and test renew/logout/error flows |
| Backend authentication | Replace Cognito-specific `token_use`/`client_id` validation in `backend/pawlocal/api/auth.py` with correct Entra issuer, JWKS, audience, scopes/client and expiry validation |
| Signup behaviour | Review the change from current username/password with no verified email to the selected Entra customer flow; approve email verification/recovery and required profile fields |
| Persistence | Reuse PostgreSQL/SQLAlchemy path in `backend/pawlocal/infrastructure/database.py`; validate TLS, pooling/reconnect and Neon wake-up; use appropriate direct migration connection |
| Schema and catalogue | Apply clean Alembic baseline; seed only approved catalogue data; verify counts, facilities and search/detail results; no old contributions or identity mappings imported |
| IaC/state | Add Azure/identity/Neon ownership design and separate environment state; preserve retained AWS edge bindings; no manual state moves/imports or broad destroy of mixed edge/app roots |
| CI/CD | Publish two images, deploy exact digests through Terraform, verify dev, manually promote ordinary prod; review workflow catalogue, provenance and concurrency dependencies atomically |
| Configuration | Update `ops/configuration/parameter-mapping.yaml` and `docs/configuration-inventory.md` with replacements and retirement history; no browser secrets |
| Telemetry/alerts | Keep browser→API→PostgreSQL trace continuity, safe logs and usable Grafana views; adapt cold-start/no-data interpretation and remove retired AWS datasource dependencies |
| Incident responder | Review provider-specific broker/promoter/receiver/IAM dependencies; keep new target inactive until independent authorization/provenance/recovery verification; runtime models remain credential-free |
| Tests/docs | Update canonical architecture, decisions, auth/OpenAPI requirements where changed, Compose parity and Terraform-only runbooks; preserve existing workflow gates |

This proposal extends existing modules rather than introducing a second application implementation. The existing API contract and domain/repository boundaries remain the starting point. See [architecture](https://github.com/alanlima/pawlocal/blob/27d99c7e8c2ba3f882471feafe603b6902cd793a/docs/architecture.md), [hosting cost baseline](https://github.com/alanlima/pawlocal/blob/27d99c7e8c2ba3f882471feafe603b6902cd793a/docs/stage4-hosting-options.md) and [monitoring plan](Monitoring-and-incident-response).

## Destroy-first execution sequence

1. **Review and scope:** approve decision, budget, outage/data-reset notice, exact retain/destroy inventory, backup/archive choice, Entra account-retirement policy and tracking issues. Review seed source/count/validation. An archive is optional and must be explicitly selected; no data migration is planned.
2. **Prepare everything before outage:** implement and review Terraform/code/workflow changes without applying billable resources. Test PostgreSQL, seed and auth integration in permitted test contexts. Prove the teardown plan preserves Route 53, CloudFront, certificates, required WAF and state/bootstrap. Refactor mixed ownership through a separately approved Terraform design if needed; do not blindly destroy a whole existing root.
3. **Quiesce:** approved maintenance window; pause ordinary releases, scheduled traffic and incident mutations so nothing recreates deleted AWS resources. Keep retained edge management available. Publish maintenance behaviour through its reviewed path.
4. **Destroy selected AWS resources:** fresh independently reviewed saved Terraform plans and explicit owner approval; delete only inventoried application/database/identity/retired automation dependencies. Retain selected edge resources and the authorities/backends needed to finish. Never cancel an in-flight apply blindly or edit state. Verify survivors, collisions and continuing charges read-only.
5. **Create dev fresh:** after separate cost/apply authorization, create scoped Azure and external-identity foundations, Neon dev project and apps. Populate secrets through the approved delivery path. Apply schema, seed and verify. No prod creation on failed dev checks.
6. **Create prod fresh:** same reviewed topology and immutable code/image versions, separate project/data/users/secrets; seed independently and verify before switching retained CloudFront origins.
7. **Accept:** validate HTTPS/origin protection, search/detail, registration/login/logout, favourites/reviews/reports and authorization; cold starts after both app and DB sleep; trace/log privacy, exporter readback and startup/error metrics; max replica enforcement and dev/prod isolation. Check real costs after representative use.
8. **Close out:** revoke retired AWS roles, parameters and credentials only after dependency checks; retain exact edge/TLS/state authorities. Update documentation and cost inventory, resume approved automation and schedule a later owner-reviewed incident-controller activation if needed.

**Failure handling:** destroy-first accepts downtime and removes the old serving environment. Recovery is redeploying the last verified Azure revision and restoring/reseeding under an agreed data policy; reverting DNS is not an AWS rollback after AWS has been destroyed. Once new users contribute, do not silently reseed away their changes. Backups/RPO/RTO must be chosen before accepting production contributions.

## Decisions left for owner review

- Confirm min 0/max 2 and initial container sizing, acceptable compounded cold-start latency, and probe cadence that does not defeat scale-to-zero.
- Choose Neon region/cloud, free versus paid recovery needs and per-project quotas; verify Australian latency and data residency.
- Confirm separate Entra tenants, new signup/email-verification behaviour and disposition of old Cognito accounts.
- Decide WAF retention and actual CloudFront plan; validate private-origin alternatives against fixed networking costs.
- Agree exact AWS retirement inventory, planned outage, archive/backup choice and an initial measured monthly spending envelope.
- Approve the concrete IAM role definitions, federation, state/secret ownership and denied-access test evidence before implementation activation.

No infrastructure, user data, live permissions or repository application code was changed for this wiki draft.
