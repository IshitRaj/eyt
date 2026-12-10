# EYT: Engineer Your Thing

**Make AI agents think beyond "it works."**

EYT is an experimental, open-source [Agent Skill](https://agentskills.io/specification) for building and reviewing **web applications and SaaS**. It tries to act as the engineering guide a user might not know to ask for: choosing a sensible architecture, avoiding generic UI decisions, writing readable code, protecting data, handling failure and checking whether real user journeys work.

**Version v0.4.0 (experimental, 10 December 2026).** This release contains research-informed engineering guidance. Its real-world effectiveness has yet to be established through controlled evaluation.

## The problem

Someone can describe the app they need without knowing to request server-side authorization, reliable write feedback, meaningful empty states, maintainable module boundaries, or a test that actually opens the sign-in screen. AI coding agents may make plausible choices that compile but fall short of those expectations.

EYT helps the agent choose an approach suited to the project, recognize likely failures and check the result.

## What changed in v0.4.0

The skill and its nine references use shorter, direct instructions. Repeated warnings and process requirements have been consolidated while keeping ownership, recovery and verification checks.

Design guidance now starts with the subject, audience and real content. Code examples clarify validation boundaries and recoverable errors. Review guidance asks agents to confirm findings and finish once the affected work is checked.

The package checker now catches skill links that would break when installed on their own. See the [changelog](CHANGELOG.md), [release notes](releases/v0.4.0.md) and [evaluation protocol](evaluations/RUBRIC.md).

## A one-minute example

A beginner asks:

> Build a reading tracker where people can sign in, save links, and mark them finished. Make it look nice.

A plausible implementation might show "Saved" before the write succeeds or protect records only through visible UI controls.

EYT asks the agent to enforce ownership, keep drafts separate from saved records, show accurate feedback and check signup through save and reload. It reports what was observed and what remains unverified.

## Install the single skill

Copy the **entire** `skills/eyt/` folder, including `references/`. Only `SKILL.md` is loaded initially by many clients; the reference files are used when relevant. Exact discovery behavior is client-specific.

### OpenCode (project-local)

```bash
mkdir -p .opencode/skills
cp -R /path/to/eyt/skills/eyt .opencode/skills/eyt
```

### Codex (project-local)

```bash
mkdir -p .agents/skills
cp -R /path/to/eyt/skills/eyt .agents/skills/eyt
```

### Claude Code (project-local)

```bash
mkdir -p .claude/skills
cp -R /path/to/eyt/skills/eyt .claude/skills/eyt
```

### Global installation

For Codex, copy the full skill folder to `~/.codex/skills/eyt`. For Antigravity, use `~/.gemini/config/skills/eyt`. Preserve local edits when replacing an existing installation. These paths were checked against the installed clients on 10 December 2026.

Restart or reload a session after installation if your agent doesn't discover new skills automatically. Consult your client documentation if the path differs. We have not independently verified every client on every version.

## Upgrading an existing installation

Replace the existing project-local `eyt` skill directory with the full `skills/eyt/` folder from v0.4.0, including all reference files. If you modified a local copy, review and preserve those changes first. Open a new agent session and confirm it loads the intended version.

The skill name and invocation remain `eyt`. Apply the guidance within the existing design, contracts and data model.

## Ask the agent to use it

**Starting a project**

> Use EYT to build a local reading tracker. Choose a simple structure and clear interface, then test saving and retrieving a link.

**Improving existing code**

> Use EYT to review this application and fix confirmed problems in code structure, data flow and UI states. Preserve approved behavior and check each correction.

**Planning only**

> Use EYT to plan this feature. Give me the user journey, main decisions, failure paths and acceptance checks.

**Release review**

> Use EYT for a read-only launch review. Run safe checks and report failures, gaps and release decisions.

Confirm that the client loads `SKILL.md`. For OpenCode, see its [skill documentation](https://opencode.ai/docs/skills).

More examples: [usage prompts](examples/USAGE_PROMPTS.md).

## What the skill includes

```text
eyt/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── skills/eyt/
│   ├── SKILL.md                  Core, executable engineering guidance
│   └── references/
│       ├── agent-failure-patterns.md
│       ├── vertical-slice-playbook.md
│       ├── code-craft.md
│       ├── ui-ux-and-accessibility.md
│       ├── architecture-and-readability.md
│       ├── decision-guide.md
│       ├── security-and-privacy.md
│       ├── data-and-state.md
│       └── verification-and-release.md
├── docs/                        Origins, field notes, limitations
├── examples/                    Prompts for different use cases
├── evaluations/                 Scenarios, rubric and results template
└── scripts/ and tests/          Static packaging checks only
```

The primary skill links to references the agent reads as needed.

## Testing and evidence

There has been one **informal, unreplicated comparison reported by a user**, reviewed by a second LLM. It reported a better end-to-end user flow in the EYT-assisted candidate, but also found a session-storage weakness there. The candidate source trees and original execution traces were not independently audited here. The reviewer report alone **does not establish causality, general improvement or security effectiveness**. Versions v0.2.0 through v0.4.0 have no controlled comparison.

To help evaluate EYT:

1. Choose a shareable task with acceptance criteria fixed before generation.
2. Run the same agent/model/environment both with and without EYT. Verify the skill was loaded and record limitations, tokens/time, and interventions.
3. Review with independent tests, including real UI journeys, security negatives, readability and extension cost. Reviewers should be blinded to the treatment if practical.
4. Publish reproducible results, including negative outcomes and extra complexity.

See the [evaluation scenarios](evaluations/SCENARIOS.md), [rubric](evaluations/RUBRIC.md) and [results template](evaluations/RESULTS_TEMPLATE.md).

### Local structural checks

```bash
python3 scripts/check_repo.py
python3 -m unittest discover -s tests -v
```

Passing these tests means the package has a valid structure and links. **It does not test that an agent follows EYT or builds better software.**

## Limits

EYT provides experimental guidance. Security, accessibility, performance and release readiness need checks suited to the application. Its original observations come primarily from **one evolving project**. Deployment and other external actions follow the user’s authorization.

See [origins and limitations](docs/ORIGINS_AND_LIMITATIONS.md) and [field notes](docs/FIELD_NOTES.md). Criticism and corrections are welcome through issues and pull requests.

## License

[MIT](LICENSE). Copyright (c) 2026 Ishit Raj. Third-party references remain under their respective terms.
