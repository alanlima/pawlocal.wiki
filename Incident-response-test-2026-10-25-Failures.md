# Failures and fixes

[Test summary](Incident-response-test-2026-10-25) · [Recovery timeline](Incident-response-test-2026-10-25-Recovery)

| Problem | What happened / correction |
|---|---|
| Alert changed during the repair | The generation guard blocked the original attempt before publication. [Screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/generation-rejection.jpg). |
| Recovery checks failed | Early attempts deployed but could not verify recovery. Later success does not change those failures. |
| Bot action would not start | Unsupported input prevented model execution. [PR #386](https://github.com/alanlima/pawlocal/pull/386) corrected it and retained the bot-user guard. [Screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/bot-startup-failure.png). |
| Publisher failed after cancellation | The candidate existed, but cancellation prevented review upload. Publisher failed downloading the review artifact. Two reviewers confirmed this. [Screenshot](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/owner-cancelled-run.png). |
| NoData produced an unrelated repair | [PR #395](https://github.com/alanlima/pawlocal/pull/395) changed sorting and passed CI, but did not fix the alert. The query was corrected manually afterward. |

## Why PR #393 was needed

[PR #393](https://github.com/alanlima/pawlocal/pull/393) fixed two problems:

- **Only firing alerts may start remediation**, even when enforcement is disabled. Receiver and controller both check this.
- **Cancellation must stop publication**, so missing review artifacts do not cause a follow-on publisher failure.

It passed 121 targeted checks, CI and independent reviews. The later natural resolved notification was ignored successfully.

## Why PR #393 showed red checks after merging

Editing its description after merge triggered authorization again. Checks [#125](https://github.com/alanlima/pawlocal/actions/runs/40169176028) and [#126](https://github.com/alanlima/pawlocal/actions/runs/40172698845) rejected it because the PR was already closed.

**The merge and deployments were unaffected.** Filtering these unnecessary checks remains a follow-up; no fix is claimed here.

## Remaining work

- Review which optional guards should be restored: [#374](https://github.com/alanlima/pawlocal/issues/374).
- Prevent unrelated changes from being accepted as incident repairs.
- Demonstrate automatic recovery with formal verification enabled.
- Resolve the separate ordinary-approval gap: [#387](https://github.com/alanlima/pawlocal/issues/387).

## Screenshots

**Generation guard:** the alert changed before publication, so the original attempt stopped.

![Generation guard rejection](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/generation-rejection.jpg)

**Bot startup:** unsupported action input stopped the model from starting.

![Bot startup failure](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/bot-startup-failure.png)

**Cancelled attempt:** cancellation prevented review upload; publication then failed on the missing review artifact.

![Cancelled workflow](https://raw.githubusercontent.com/wiki/alanlima/pawlocal/images/evidence/2026-10-25/owner-cancelled-run.png)
