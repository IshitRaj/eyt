# Keep state and recovery consistent

## Give each kind of state an owner

| State | Owner and lifetime |
| --- | --- |
| Saved record | Authoritative server or deliberately local store, with defined ownership and durability |
| Draft | User's unsaved work, retained through recoverable failures |
| Query cache | Disposable result scoped to the account and query |
| Pending operation | The item or intent being processed |
| Appearance preference | Local or account setting, as the product requires |
| Offline outbox | Durable unsynced work with identity and clear sync status |
| Activity event | Recorded event or explicitly defined derived metric |

Keep these roles distinct when they share a store or component. A failed read should preserve the distinction between unavailable data and an empty collection. Display limits apply to the view, with retention decided separately.

## Handle writes by outcome

For an important write, trace input, authorization, the change, confirmation and recovery.

- On a known failure, keep the prior confirmed state and recoverable draft.
- On an unknown outcome, reconcile with the operation that may already have committed.
- On a concurrent edit, compare revisions and offer a safe way to review or reapply the draft. Choose a conflict policy appropriate to the data.
- For Undo, restore against current versions and relationships.
- On an account or view switch, keep late responses bound to the context that started them.

Choose transactions, uniqueness constraints, version checks or idempotency according to the invariant.

### A lost save response

The server creates an item, but the response is lost. Retrying safely requires the original intent.

1. Keep the payload and a stable operation identity.
2. Scope that identity to the actor and operation on the server.
3. Reject its reuse for different input.
4. Return or discover the committed result if it already exists.
5. Keep the draft recoverable while confirmation is pending.

Define retention and concurrent admission for idempotency keys. A simple local setting may need only an atomic write. Use the smallest mechanism that preserves the promised behavior.

## Relations, counts and history

Use stable IDs for identity and names for display. Validate related records within the actor's access scope. Keep related writes and counters consistent under concurrency. Define whether deletion refunds a quota and how import, restore and retry affect it.

Store instants with clear timezone conversion. Treat calendar dates as dates. Decide whether a metric describes current state, first completion or repeated events, then preserve the data needed to calculate it.

## Migration, import and export

- Make migrations bounded, testable and reversible where practical. Keep demo setup separate from normal reads.
- Scope imports to selected records, preserve relationship mapping and handle retries. Offer a preview when it helps users assess the change.
- Export the promised scope, exclude credentials and report interrupted output. Batch or stream large datasets.
- Check that supported exports can be imported within the documented limits.
- Define retention for deleted records, Undo, backups and logs. Account erasure needs to cover those copies too.

For extensions and sync, verify account pairing, narrow capabilities and revocation. Keep offline work associated with its original account. A popup's profile label alone cannot authorize an upload. Local encryption protects only within its stated threat model.
