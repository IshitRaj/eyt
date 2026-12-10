# Choose the right level of engineering

Start with the user's task, existing conventions, data at risk and likely changes.

## Questions that affect the design

- Who uses it, and which records can each person access?
- What must survive a reload, device loss or failed request?
- What happens during retries, account changes or interrupted operations?
- Which UI, API and data contracts already exist?
- What evidence would show the main task works?

Resolve routine choices from the project. Ask the user when an answer materially changes the product or risk.

## Match the structure to the need

| Project | Useful starting point |
| --- | --- |
| Static site | Semantic content, responsive layout and minimal client code |
| Local app | Clear persistence and recovery, with export or backup if the data matters |
| Account-based app | Verified sessions, record ownership, server validation and abuse controls for exposed operations |
| Multi-tenant service | Tenant scope in queries, relations, workers and exports, with atomic changes where records must agree |
| Payments or high-impact work | Provider verification, reconciliation, auditability and appropriate professional review |

Reuse the current framework and storage where they fit. Add a backend, queue, cache or abstraction for a specific requirement or failure mode. For a significant choice, briefly record the reason, trade-off and how to check it.

## Turn requirements into checks

Choose the rows relevant to the feature.

| Operation | Requirement | Check |
| --- | --- | --- |
| Private item | Only authorized users can access it | Another account attempts a read |
| Save | Feedback matches persistence | Drop a committed response and retry; inspect for duplicates |
| Concurrent edit | Newer work survives | Two clients update the same revision |
| Import | Selected records retain their relationships and fit limits | Try partial and oversized input |
| Delete and Undo | Restore respects later changes | Attempt a stale or foreign restore |
| URL preview | Fetches stay within allowed destinations | Follow a redirect to a private address |

Use [data and state](data-and-state.md) and [security](security-and-privacy.md) for the mechanisms behind these checks.
