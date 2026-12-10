# Contributing to EYT

EYT is experimental. Useful contributions show a specific problem, a practical correction and a way to check it.

## Propose guidance

Explain when a rule applies, which decision it changes and where it could add unnecessary work. Use a concrete example with a verification step. Code examples should preserve behavior or explain the intended change. Connect UI guidance to user goals, content and accessibility.

For a security lesson, show another case where it should apply and a legitimate operation that should still succeed. A repair on the original case establishes that repair's result.

Report where EYT adds complexity, misses a failure or changes an approved design.

## Report results

Use the [rubric](evaluations/RUBRIC.md) and [results template](evaluations/RESULTS_TEMPLATE.md). Include the task, starting code, agent and model versions, EYT revision, tools, permissions, loading evidence, commands, results and costs where available. Include failed and inconclusive runs.

Share public or synthetic reproductions. Redact private code, user data and credentials from artifacts.

## Edit the skill

Keep one installable `skills/eyt/SKILL.md`. Put task-specific detail in its linked references. Use short, conditional instructions and familiar language. State evidence limits.

Run:

```bash
python3 scripts/check_repo.py
python3 -m unittest discover -s tests -v
```

Review the diff for contradictions, repetition and unrelated changes. These checks cover packaging and links. Agent effectiveness needs separate evaluation.

## License and sources

Contributions are distributed under the repository's MIT license. Link and paraphrase sources within their terms. Label project anecdotes and preliminary findings with their limits.
