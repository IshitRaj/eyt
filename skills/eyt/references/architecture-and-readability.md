# Keep responsibilities easy to find

Organize code so a developer can locate a behavior, understand its effects and change it safely. Follow the project's structure.

## Choose useful boundaries

An account-based feature may have these responsibilities.

- UI renders state and accepts user actions.
- A client adapter handles requests, cancellation and account-scoped caches.
- A route parses input, obtains verified identity and maps responses.
- A feature operation applies business rules and coordinates the write.
- A storage or integration adapter owns queries, transactions and provider details.
- Shared contracts hold types and rules used by real callers.

Combine responsibilities when they remain easy to understand together. Extract a module when it clarifies ownership or shares a stable rule. Similar-looking syntax alone is a weak reason to create an abstraction.

## Review the actual path

Trace a representative request and ask:

- Where are input, ownership and business rules checked?
- Can the caller and side effects be found easily?
- Are drafts, cached results and durable records distinct?
- Are errors specific enough to handle safely?
- Is legacy data converted at a clear boundary?
- Does each abstraction solve a current problem?

For a crowded route, separate transport parsing from the operation it invokes. Keep existing input normalization, error codes and cursor behavior while moving code. See [code craft](code-craft.md) for examples.

## Investigate changes that spread

A new dependency cycle or a copied policy can signal unclear ownership. Compare the affected paths with their earlier versions. If bulk import copies save validation, try an invalid record through both entry points before sharing the rule. Preserve differences that come from different contracts. Finish when the specific concern is resolved or explained.

## Refactor and migrate in small steps

Capture accepted behavior, including failure paths, before moving it. Keep a working path through each step. For stored-data changes, plan conversion, compatibility, rollback and recovery.

Preserve unfamiliar records for investigation when parsing fails. Replace recovery or Undo behavior with equivalent protection before removing the old implementation. Migrate callers before deleting a legacy API.

## Measure performance where it matters

Investigate unbounded reads, N+1 queries, repeated fetches, stale requests and unnecessary polling. Measure the affected path with representative data and workload. Use indexes, pagination, caching or request coalescing where they address the measured problem. Preserve ownership, retry and transaction guarantees while optimizing.
