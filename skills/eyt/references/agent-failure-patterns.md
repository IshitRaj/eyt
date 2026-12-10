# Investigate likely failure patterns

These examples come from one project's corrections and an informal comparison. They identify risks to check when relevant to the product.

For a suspected pattern, trace the cause, choose a proportionate correction and verify the result.

| Pattern | Risk | Better approach | Check |
| --- | --- | --- | --- |
| Dashboard with invented charts or activity | Misrepresents product state | Genuine empty state or labeled demo content | Open a fresh account |
| Saved feedback before persistence | Data loss hidden by success | Confirm the write or provide optimistic recovery | Fail the write and inspect the draft |
| Local storage presented as a cloud account | Missing identity and sync | State the local guarantee or implement server ownership | Try another browser and account |
| Seeds merged during normal reads | Deleted data returns or corrupt data is overwritten | Separate setup, migration and reads | Delete a sample item, reload and force a parse failure |
| Display slice also limits stored data | Saved records disappear | Separate view limits from retention | Save more than the visible page |
| One component handles unrelated features | Hard-to-follow effects and races | Group by responsibility | Trace one behavior and its dependencies |
| Dense coercion and branching | Hidden validation and fallback behavior | Named decisions and explicit branches | Follow valid and invalid input |
| Layers without a current purpose | More navigation and maintenance | Cohesive modules | Identify what each layer solves |
| Every section uses the same cards and badges | Weak hierarchy | Layout based on content and action | Find the main action with decoration removed |
| Optional taxonomy blocks the main task | First use requires unnecessary decisions | Defer optional organization | Save before choosing folders or tags |
| Slow, empty and failed reads look alike | User cannot choose a recovery action | Distinct, contextual states | Simulate each response |
| Every action replaces the screen with a spinner | Lost focus and context | Feedback on the affected item | Slow a request and inspect scroll and focus |
| Signed-out sign-in route redirects to itself | Entry point fails | Correct route protection | Register and sign in through navigation |
| Repeated create after a timeout | Duplicate record | Reconcile the original intent | Drop a committed response and retry |
| Previous account's response updates the new view | Private data or effects cross accounts | Bind responses to their initiating context | Switch accounts during a request |
| Undo restores a stale snapshot | Newer edits are lost | Restore against current versions | Edit related data before Undo |
| Build success treated as launch evidence | Primary flow remains untested | Exercise the claimed behavior | Navigate, save, reload and test failure |
| Browser reruns without a question | Cost with little diagnostic value | Choose a hypothesis and focused check | State the expected observation |

See [security](security-and-privacy.md) for session storage, enumeration, input and ownership checks. Use [data and state](data-and-state.md) for retries, cache scope and recovery, and [UI/UX](ui-ux-and-accessibility.md) for hierarchy and interaction.

When the user knows the outcome but lacks technical detail, choose sensible defaults and briefly explain the trade-off. For example:

> I'll keep the save form available after an error and check that each account can retrieve only its own entries. I'll test signup through save and reload.

Judge each pattern by its consequence in this project. Local storage, cards and abstractions can all fit a justified design.
