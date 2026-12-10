# Design for the user's task

Use this guide for screens and interactions. In an existing product, work with its approved components, tokens, content and behavior.

## Choose a direction

For a new design, describe the subject, audience and intended experience in a sentence or two. Use a supplied taste guide to shape it. A personal story may work as a compact narrative with real objects. A planning product may explain itself through an editable example. A technical resource may demonstrate the behavior it teaches.

Compose the page with real copy and available assets. Let sections connect while giving different content the layout it needs. A comparison benefits from aligned values. A story may need text and an inline photograph. Ask whether the composition still expresses its subject with the logo removed.

Try typography with a real headline, paragraph and control label. Give color and motion specific jobs, such as marking a selection or showing where an item moved. Reuse a small system of type, space, color and components. Add variations for content or interaction needs.

For dense applications, keep navigation and controls predictable. When adapting an interface to another platform, check its current guidance for navigation, back behavior and input.

## Make hierarchy useful

Start with what brought the person here, what they need next and how they will recognize the result.

| Situation | Design choice | Check |
| --- | --- | --- |
| Equally prominent dashboard cards | Emphasize information that changes the next decision. Use cards for browsable items, rows for comparisons and sequences for ordered work. | Locate an item needing attention and act on it. |
| A heading repeats a badge or nearby label | Keep words that identify content, state or action. | Remove the repetition and check heading navigation. |
| Content feels crowded or disconnected | Align comparable fields and keep labels close to their values. Separate unrelated groups more clearly. | Try long names and wrapped text. |
| Everything competes for attention | Use emphasis to support reading order, state or identity. | Check foregrounds on actual backgrounds and supported themes. |
| An icon or surface looks actionable | Use recognizable controls and accessible names. Add visible labels where meaning is unclear. | Find and activate it by keyboard and touch. |

Use a genuine empty state for first use and label sample content. [USWDS card guidance](https://designsystem.digital.gov/components/card/)

Let users reach a useful result before optional setup. Keep prerequisites where proceeding without them would produce a wrong or unsafe result. In a link-saving popup, show the recognized page beside Save and defer optional filing.

Match action labels to their outcomes. “Review booking” should open details. “Request booking” should explain that confirmation is still pending.

## Show state and recovery

| State | Useful feedback |
| --- | --- |
| Loading | Preserve relevant context while waiting. |
| Empty collection or search | Offer a first action or a way to adjust the query. |
| Failed read | Identify the failure and offer recovery. |
| Pending or failed save | Show feedback near the action, retain safe input and prevent duplicate submission. Connect field errors to their inputs. |
| Confirmed, queued or uncertain write | State what changed and what is durable, local or awaiting confirmation. |
| Conflict, Undo or expired session | Identify the affected record and the next step. Keep drafts scoped to the right account. |

After a transaction, show the result and what happens next. A booking request should retain its requested time and confirmation status somewhere the user can find after dismissing a notification. Include a reference or response time when the service supplies one. A routine edit may need only the updated value in place. [GOV.UK confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/)

## Build and inspect the experience

Use semantic markup and the project's rendering approach. Add client behavior where interaction needs it. Give images stable dimensions and suitable sizes so fonts and assets can load without disrupting reading. Inspect the complete page after assembling its sections.

Follow the changed task from entry point to result. For a save, try failure, retry and reload. For search, change the query while an earlier request is pending. Use screenshots to compare appearance and interaction checks to test behavior.

- **Keyboard and assistive use.** Use native controls where they fit. Check labels, logical order and visible focus, including around sticky content. Announce meaningful status changes without taking focus or repeating updates. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- **Dialogs.** Check the accessible name, initial focus, tab order, Escape and focus return to the opener or next logical control. [WAI-ARIA dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- **Responsive layout.** Resize through layout changes and increase text size. Try a long title just before controls stack. Check reading order, target spacing and reachable actions. Keep necessary two-dimensional scrolling local where possible. [WCAG reflow](https://www.w3.org/TR/WCAG22/#reflow)
- **Color and motion.** Check contrast and state indicators on their actual surfaces and themes. Pair color with another cue. With reduced motion enabled, the result should remain clear. [Use of color](https://www.w3.org/TR/WCAG22/#use-of-color) and [non-text contrast](https://www.w3.org/TR/WCAG22/#non-text-contrast)

Report the paths, states and input methods exercised. Observe a representative user when the question is whether the intended audience understands the flow.
