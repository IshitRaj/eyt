# Make code easy to follow

A maintainer should be able to find where a behavior starts, which values it trusts, what it changes and how failures are handled.

## Name decisions

Separate parsing, policy and effects when an expression hides their meaning.

Hard to inspect:

```ts
const rows = (await db.find({ owner: user.id, q: q?.trim() || undefined, limit: Math.min(100, +(limit || 24)) })).filter(x => !x.deletedAt).map(x => ({ ...x, label: x.title || x.url }));
```

A clearer shape:

```ts
const searchText = query.search?.trim() || undefined;
const pageSize = parsePageSize(query.limit);

const records = await listOwnedPages({
  workspaceId: context.workspaceId,
  searchText,
  pageSize,
  excludeDeleted: true,
});

return records.map(toPageListItem);
```

Here the query scope and mapping are visible. The called functions still need to validate the page size and enforce scoped filtering. Preserve accepted inputs and error behavior when applying this shape to existing code.

Use a short ternary when it reads naturally. For several distinct states, explicit branches can be easier to follow.

```ts
if (pending) return renderLoading();
if (error) return renderError(error);
if (rows.length === 0) return renderEmpty();
return renderRows(rows);
```

A failed fetch should reach the error state.

## Group code by responsibility

Keep a function focused on a cohesive operation. Extract when it clarifies ownership or removes repeated rules. Leave simple expressions inline when a helper would add navigation.

An expense feature might use these files:

```text
features/expenses/
  ExpenseForm.tsx       Inputs and feedback
  ExpenseList.tsx       Loaded items
  expense-contract.ts  Shared input types
  expense-service.ts   Account-scoped operations
  expense-store.ts     Queries and transactions
```

Adapt this to the project. A small feature can combine service and storage. Shared code earns its place through real consumers. See [architecture](architecture-and-readability.md) for boundary choices.

## Represent states clearly

Use a shared representation when several flags must stay in sync.

```ts
type LoadState<T> =
  | { kind: 'loading' }
  | { kind: 'ready'; value: T }
  | { kind: 'error'; message: string };
```

A button with one pending bit can stay that simple. Keep saved records, drafts and cached results distinct. See [data and state](data-and-state.md) for their lifetimes.

## Keep validation and failures traceable

Parse untrusted input into the values a feature uses. Internal callers can reuse that result. An HTTP route might convert an amount to a validated monetary value before calling a budget operation. The operation still checks current budget and ownership. Imports and external responses have their own input boundaries.

Keep transport details in the adapter so changing an HTTP response leaves the budget calculation intact. Give callers enough error information to recover. A rejected amount can produce field feedback. An unavailable store can offer retry. An empty-list fallback would hide the difference.

When replacing a helper, migrate its callers and preserve supported inputs and errors before removing the old path.

## Explain the reason in comments

A useful comment records a constraint a reader might otherwise miss.

```ts
// Reuse the key because the server may have committed before the timeout.
const retryKey = pendingIntent.key;
```

Names and code should explain routine steps.

## Review as a maintainer

Trace a real request through input, validation, policy, storage and feedback. Look for vague names, hidden coercions, unrelated responsibilities and repeated rules.

For a refactor, check accepted and rejected inputs before and after. Confirm moved files remain included in project checks. Ask where a new category, validation rule or recovery action would need an edit. That exercise gives more useful feedback than file length or formatter output alone.
