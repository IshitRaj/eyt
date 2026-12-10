# Practical prompts for EYT

Describe the outcome and constraints. Use `$eyt` if the agent needs an explicit invocation.

## Start a local app

> Use $eyt to build a personal recipe saver with a quiet mobile interface. Keep recipes on this device. Explain persistence and recovery, then build and test the main flow.

The agent should make the local storage guarantee clear and choose an appropriate backup or export approach.

## Build an account-based app

> Use $eyt to build private notes with email sign-in. Each account owns its notes. Implement save, edit and reload, then test invalid input and access from another account.

Look for verified identity, persisted records and ownership checks at the server.

## Design a new interface

> Use $eyt to build a calm, editorial project journal. Use my taste guide and real content. Choose a coherent visual direction and check empty, loading and error states on mobile and keyboard.

The layout should fit the content and task, with a consistent visual system.

## Preserve an approved design

> Use $eyt to refactor this app's data flow while preserving the approved appearance and interactions. Reuse its components and report the regression checks you ran.

Look for a clear internal change and evidence covering affected UI states.

## Investigate an uncertain save

> Use $eyt to fix duplicate entries after a save timeout. Preserve the draft and account boundaries. Check what happens when the server commits but its response is lost.

The retry should reconcile the original intent.

## Review launch readiness

> Use $eyt for a read-only launch review. Inspect access control, secrets, error recovery, data lifecycle and operations. Run safe checks and report blockers and gaps.

The result should identify what was checked and which release decisions remain.

## Plan a feature

> Use $eyt to plan an appointment-booking service. Give me the user flow, data model, key risks and acceptance checks.

Look for clear reservation and timezone decisions.

## Improve readability

> Use $eyt to simplify the path from form submission to storage. Preserve accepted inputs, responses and UI. Address unclear names, dense branching and mixed responsibilities, then check the changed path.

A useful refactor makes decisions easier to locate while preserving behavior.
