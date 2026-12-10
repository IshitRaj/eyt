# Match checks to the claim

Choose a check that can expose the failure you care about. Use existing project tools where they fit.

## Choose the evidence

| Check | What to examine |
| --- | --- |
| Review and static checks | Diff, secrets, dependencies, formatting, types, imports and unused code |
| Unit tests | Validation, policy, calculations, ordering and edge cases |
| Component tests | Interaction state, timers and stale callbacks |
| Integration tests | Ownership, transactions, retries, migrations and provider failures |
| Browser interaction | Navigation, forms, focus, layout and the primary journey |
| Deployed preview | Runtime, headers, configuration and smoke flows with isolated data |

A build establishes that the build succeeded. Browser behavior, account isolation and performance each need checks that exercise those properties. Screenshots cover selected visual states.

For larger work, check each completed journey, then run shared checks at the end. After a correction, rerun affected checks and broaden when shared code or new evidence warrants it. Record the revision and outcome.

## Check whether assertions can catch a fault

Derive expectations from the requirement or an independent fixture. A test calculating its expected value with the implementation can repeat the same mistake.

For a failed save, assert that the draft survives and the stored value is unchanged. For a bug fix, run the check against the earlier code when practical. It should fail for the reported reason and pass after the fix. If it passes both times, inspect setup, entry point and assertion.

For a new suite, try a plausible fault in a disposable copy. Keep the shipped implementation free of deliberate faults.

## Review findings before acting

Identify the supported input or action that reaches a finding and its consequence. Confirm it with a reproduction, project requirement or code trace. Fix demonstrated issues within scope. For unresolved concerns, state what evidence would decide them.

Once confirmed findings are addressed and affected checks pass, finish the review. Reopen it for a new defect or changed requirement. If a fix spreads into unrelated modules, revisit the original failure and look for a smaller correction.

When a tool warning clears, check that the feature still works. Deleting an export route can clear a dependency warning while breaking export.

For an open-ended audit, name the contracts and entry points inspected. Checking a private list leaves export and background jobs to examine separately.

## Exercise the user's entry point

Direct HTTP tests can pass while browser navigation fails. An informal v0.1.0 comparison reported a sign-in page that redirected to itself despite passing API checks. The underlying implementation was not independently reproduced.

For an authentication change, open the app signed out, register, reach private data, sign out and sign in again. Confirm the earlier session is revoked and another account is denied access to those records.

For a significant refactor, trace input through validation, authorization, storage and visible feedback. Preserve accepted inputs and negative paths. See [code craft](code-craft.md) for readability checks.

## Prepare an authorized release

Apply the checks relevant to the deployment.

- Confirm the revision, lockfile, build commands and environment contracts.
- Review secrets in changed files, relevant history and public bundles. Rotate exposed credentials.
- Isolate test, preview and production data and access.
- Check session cookies, origins, redirects and runtime metadata.
- Review migrations with backup, restore and rollback plans suited to the data.
- Identify monitoring, recovery ownership and external gates such as app-store or payment-provider approval.
- Promote within the user's authorization and run a smoke check on the actual deployment.

## Report observed results

State what changed, which commands or flows ran, the environment and any failures or gaps. Use the form below when helpful.

```text
Outcome: [change or review]
Checks:
- [command or flow] -> [result, revision and environment]
Unverified:
- [remaining check and reason]
Release status: [decision, if relevant]
```

Report unavailable browser or deployment checks explicitly. Keep claims within the evidence gathered.
