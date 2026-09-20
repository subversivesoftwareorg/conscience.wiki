# Evaluating a Pull Request

Run the ethical analysis scoped to a single PR: what deserves attention and what is worth discussing about what that PR introduces.

## Quick version

```bash
conscience examine --pr https://github.com/your-org/your-repo/pull/42
```

## URL formats

Both full URLs and short forms work:

```bash
# Full GitHub URL
conscience examine --pr https://github.com/your-org/your-repo/pull/42

# Short form
conscience examine --pr your-org/your-repo#42
```

## The interval is the PR's lifetime

A PR analysis covers the time from the PR being opened to it being merged (or closed, or now if it's still open). AI sessions that overlap that window are included; sessions from before or after are not. The snapshot header shows the exact interval.

## What you get

The output starts with the PR's metadata:

```
  Conscience — PR #42: "Add user authentication"
  by alice | +681/−196 | 21 files | 3 review comments
```

Then the snapshot header and the standard analysis scoped to that PR's data. Add `--full` for every signal, the scorecard, and all reflection questions. Signals that commonly fire for individual PRs include:

- **Prompt injection risk** — if the PR body contains patterns that could manipulate AI tools
- **Review engagement** — whether the PR has review comments
- **Contribution concentration** — whether the PR's commits are from a single author

## Adding AI session context

The current directory is the project by default. If your checkout lives elsewhere, pass `--project`:

```bash
conscience examine --pr your-org/your-repo#42 --project ~/code/your-repo
```

This correlates the PR with your AI sessions during its lifetime: token consumption, tools used, session duration, and signals like AI dependency ratio and tokenmaxxing.

## JSON output

```bash
conscience examine --pr your-org/your-repo#42 --json
```

Emits the full snapshot. The `signals`, `scorecard`, and `reflections` keys are at the top level.

## Using in CI

You can run `examine --pr` in a GitHub Actions workflow to check PRs automatically. See [[Setting Up CI-CD]] for the full workflow.

## Related

- [[Command Reference]] — full `examine` flags
- [[Security Signals]] — what prompt injection detection looks for
- [[The Seven Principles]] — what the scorecard measures
