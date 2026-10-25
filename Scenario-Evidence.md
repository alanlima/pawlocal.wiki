# Scenario Evidence

This section records what PawLocal actually did in a named scenario: the trigger, observed behavior, supporting evidence, interventions and remaining limits. It complements the specifications; a successful workflow alone does not establish recovery.

## Recorded campaigns

| Date | Scenario campaign | Recorded result |
|---|---|---|
| 25 October 2026 | [Incident response under continuous traffic](Incident-response-test-2026-10-25) | Automatic application remediation demonstrated. A separately owner-approved manual alert-query correction restored observed Normal. The natural resolved webhook was ignored without starting another incident run during the captured window. |

## How to read an outcome

- **Observed recovery:** continuing traffic and alert observations support recovery for the stated interval.
- **Partial chain:** some stages completed, but production or recovery was not established.
- **Escalated / failed:** the run stopped; inspect the failing stage and any partial publication or deployment.
- **Cancelled:** an operator stopped the attempt; later errors may be cancellation side effects.
- **Ignored as expected:** the input was deliberately admitted to no remediation, such as a resolved-only notification.
- **Defect demonstrated:** the system completed operations that did not address the admitted symptom.

Keep operational success, skipped checks, policy certification and actual recovery separate. The October campaign used an owner-approved default-off enforcement toggle. Its finalizers recorded **RELEASE_COMPLETED_UNVERIFIED**, not formally verified RECOVERED. The evidence records observations without rewriting those receipts.

## Evidence record for another scenario

Use a dated page and add it to the campaign index. Keep these fields:

| Field | What to record |
|---|---|
| Scenario and expected behavior | User journey or control being exercised; expected observable result |
| Preconditions and trigger | Environment, release, automatic alert versus manual replay; approval scope |
| Timeline | Alert, delivery, admission, actual agent-process receipt, review, CI, merge, releases and recovery |
| Identity | Exact run, issue, PR and release/image references; do not select an unrelated green deployment |
| Actual result | What happened, including skipped or failed stages |
| Evidence | Original safe screenshots, public run links, selected observations and an artifact catalogue |
| Interventions | Traffic stops, manual edits, replays, reversions or approval changes, with timestamps |
| Limits and follow-up | Unobserved details, bounded observation window, unresolved defect and linked backlog |

Use Australia/Brisbane time with a UTC counterpart for machine-log correlation. A job starting is not the same as a model receiving its prompt. State when timestamps were reconstructed from durable records rather than captured live.

## Publication boundary

Publish summaries and original screenshots that are safe for the public repository. Keep credentials, raw operational logs, private telemetry endpoints and private infrastructure identifiers in the owner's local archive. Do not reconstruct or generatively edit evidence screenshots. Label sanitized observations as summaries, not raw packets or screenshots.

GitHub run links provide provenance, but their logs and artifacts remain subject to retention. The dated campaign includes selected archived images and a document catalogue. Repository [setup](https://github.com/alanlima/pawlocal/blob/main/docs/oncall-setup.md) and [troubleshooting](https://github.com/alanlima/pawlocal/blob/main/docs/oncall-troubleshooting.md) remain the canonical operating guides.
