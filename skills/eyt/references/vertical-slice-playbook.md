# Worked example: an expense feature

Use this example to connect requirements, code, UI and verification. Adapt it to the project's stack and scope.

## Request

> Build an expense tracker where people sign in, add expenses, filter by month and see a monthly total. Make it look nice.

## Establish the behavior

The primary journey is signup, add expense, see the row and monthly total, then reload.

The database owns accounts and expenses. The client owns drafts and pending feedback. Each account can access its own expenses, categories and totals.

For a single currency, store minor units as integers. Define calendar dates and month boundaries. For multiple currencies, define conversion or separate totals.

Give Add expense a clear position, then group entries and totals by their meaning.

## Trace the request

```text
ExpenseForm
  -> validated draft and verified session
  -> createExpense
  -> input, ownership and money/date rules
  -> durable insert
  -> saved expense or explicit error
  -> confirmed row and updated total
```

On failure, preserve the draft. If the outcome is unknown, reconcile the original intent before retrying. See [data and state](data-and-state.md).

Use the framework's existing route or action mechanism. A possible structure is:

```text
app/expenses/page.tsx             Page and initial data
features/expenses/ExpenseForm.tsx Inputs and feedback
features/expenses/expense.ts      Validation and operation
features/expenses/expense-db.ts   Queries and transactions
features/auth/                   Session integration
```

Combine small, cohesive modules where that makes the path easier to follow.

## Make the rules visible

Illustrative TypeScript:

```ts
async function createExpense(
  session: VerifiedSession,
  untrustedInput: unknown,
): Promise<Expense> {
  const input = parseExpenseInput(untrustedInput);

  return expenseStore.create({
    ownerId: session.userId,
    description: input.description,
    amountMinor: input.amountMinor,
    occurredOn: input.occurredOn,
    category: input.category,
  });
}
```

The real implementation must verify session validity, authorize the category and persist the write. Apply the relevant [security controls](security-and-privacy.md) around this path.

## Design the states

- First use shows an empty month and an Add expense action.
- Inputs have labels and useful validation feedback.
- Saving shows local feedback and prevents duplicate submission.
- Failure retains entered values and offers retry.
- Success shows the saved row and recalculated total.
- Narrow layouts support long descriptions and reachable controls.

## Verify the feature

1. Register, add an expense and reload.
2. Add `1.25` and `2.35` in one currency. The displayed total is `3.60`.
3. Have account B attempt to read, edit and delete A's expense, attach A's category and access A's totals.
4. Submit invalid amounts and dates. Check for useful feedback and no partial write.
5. Fail the write or drop its response. Check the draft and duplicate prevention.
6. Complete the flow by keyboard and at a narrow width.

Report which checks ran and which remain.

## Review maintainability

Locate where to add a category, change month boundaries, check ownership and decide save success. Simplify paths that require reading unrelated code or navigating wrappers.

A useful handoff states the behavior delivered, the main decisions, observed checks and remaining gaps.
