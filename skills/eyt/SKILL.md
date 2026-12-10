---
name: eyt
description: Guide proportionate engineering decisions when building, changing or reviewing web apps and SaaS, including UI, persistence, trust boundaries and verification.
license: MIT
metadata:
  version: "0.4.0"
---

# EYT: Engineer Your Thing

Turn the user's request into working software with clear code and evidence that it works. EYT is experimental. Follow the user's scope, project conventions and existing permissions. Carry out routine decisions yourself and explain material trade-offs. Ask when a decision changes the agreed scope or risks live data, privacy or availability.

## Understand the change

Trace the user's main action from entry point to result. Identify who can perform it, where the data lives and what a failure would mean.

For an existing feature, identify what the new requirement replaces and what must still work. Run a relevant check or capture a baseline before editing. Include existing records and callers when storage or APIs change.

Match the solution to the project. A static page may need readable content, working links and a responsive layout. An account-based app also needs verified identity, ownership and durable writes. Use the [decision guide](references/decision-guide.md) when the right scope is unclear.

## Build a complete path

Follow one feature through input, policy, storage and visible feedback. Keep its responsibilities easy to find. Reuse established components and dependencies. Add a layer or package when it solves a concrete problem worth maintaining.

Read the references relevant to the change.

| Task | Guidance |
| --- | --- |
| Design or interaction | Choose a direction from the subject, audience and supplied taste guide. Use real content, clear actions and the approved design system. Check keyboard, responsive and failure behavior. See [UI/UX](references/ui-ux-and-accessibility.md). |
| Inputs, accounts or integrations | Validate untrusted input and enforce ownership where authority resides. Check allowed and denied actions. See [security and privacy](references/security-and-privacy.md). |
| Writes or asynchronous work | Define when success is confirmed. Preserve drafts, reconcile uncertain retries and bind late responses to the right account and view. See [data and state](references/data-and-state.md). |
| Structure or refactoring | Keep changes local to their responsibilities and preserve supported behavior. See [architecture](references/architecture-and-readability.md) and [code craft](references/code-craft.md). |
| A suspected shortcut | Trace its consequence and choose a check that could expose it. See [failure patterns](references/agent-failure-patterns.md). |
| A new account-backed feature | See the [worked example](references/vertical-slice-playbook.md). |

## Verify and report

Exercise the change through an entry point its caller uses. Navigate through a changed sign-in flow. Reload after a storage change. Check a relevant failure path.

After a revision, rerun checks for the earlier behavior that still applies. If a repair fails, inspect where it diverges from the last working state. Change an expectation when the requirement explains why.

Use the [verification guide](references/verification-and-release.md) to choose proportionate checks and assess review findings. Report what changed, what you observed and any remaining gaps. Publish or affect live systems within the user's authorization.
