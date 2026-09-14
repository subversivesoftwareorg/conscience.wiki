# Evaluating a Pull Request

Run the full ethical analysis scoped to a single PR — signals, scorecard, and reflection questions focused on what that PR introduces.

## Quick version

```bash
conscience evaluate --pr https://github.com/your-org/your-repo/pull/42
```

## URL formats

Both full URLs and short forms work:

```bash
# Full GitHub URL
conscience evaluate --pr https://github.com/your-org/your-repo/pull/42

# Short form
conscience evaluate --pr your-org/your-repo#42
```

## What you get

The output starts with the PR's metadata:

```
  Conscience — PR #42: "Add user authentication"
  by alice | +681/−196 | 21 files | 3 review comments
```

Followed by the standard three-layer analysis (signals, scorecard, reflections) scoped to that PR's data. Signals that commonly fire for individual PRs include:

- **Prompt injection risk** — if the PR body contains patterns that could manipulate AI tools
- **Review engagement** — whether the PR has review comments
- **Contribution concentration** — whether the PR's commits are from a single author

## Adding AI session context

If you worked on the PR using Claude Code, pass `--project` to correlate the PR with your AI sessions:

```bash
conscience evaluate --pr your-org/your-repo#42 --project ~/code/your-repo
```

This enriches the analysis with AI session data — token consumption, tools used, session duration — and enables signals like AI dependency ratio and tokenmaxxing.

## JSON output

```bash
conscience evaluate --pr your-org/your-repo#42 --json
```

## Using in CI

You can run `evaluate` in a GitHub Actions workflow to check PRs automatically. See [[Setting Up CI-CD]] for the full workflow.

## Related

- [[Command Reference]] — full `evaluate` flags
- [[Security Signals]] — what prompt injection detection looks for
- [[The Seven Principles]] — what the scorecard measures
