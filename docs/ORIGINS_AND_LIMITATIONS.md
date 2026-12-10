# Origins and evidence limits

## Where EYT came from

EYT began with engineering notes from one personal web/extension project. They covered backend contracts, design reviews, persistence, account recovery and release checks. The examples were generalized for other projects. The original source documents, private code and operational data remain outside the public repository.

The full application and its reported results were not independently audited during EYT's preparation.

## What has been observed

A user ran one v0.1.0 comparison on a reading tracker, reviewed by another LLM. The report described a broken browser sign-in flow in the baseline and a working flow in the EYT candidate. It also found a session-storage weakness in the EYT candidate.

The candidate source and raw execution traces were unavailable for independent review. This comparison cannot establish that EYT caused the differences.

Version 0.2.0 added explicit decisions, code examples and browser checks. Version 0.3.0 shortened the core and improved the comparison protocol. Version 0.4.0 simplifies the wording and adds design, code-boundary and review guidance. See the [release notes](../releases/v0.4.0.md).

## What remains to evaluate

Versions v0.2.0 through v0.4.0 have no controlled comparison establishing an improvement in defects, security, readability or UI quality. EYT has also had no independent security review, usability study or accessibility audit.

The package checks verify structure and local links. Following the guidance still requires verification suited to the application.

Input validation, server authorization, recovery and secret handling align with established engineering guidance. How much the skill changes agent behavior, and at what cost, remains an evaluation question. Claims about generic visual patterns and instruction effectiveness need broader testing.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [OWASP ASVS](https://asvs.owasp.org/) and [Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)

These sources inform the guidance and offer ways to assess it. They have not endorsed EYT.

## Contribute evidence

Share reproducible prompts, public code or synthetic fixtures, agent and model versions, the EYT revision, loading evidence and observed results. Include failures, extra complexity and resource costs. Use the [comparison protocol](../evaluations/RUBRIC.md) and sanitized artifacts.
