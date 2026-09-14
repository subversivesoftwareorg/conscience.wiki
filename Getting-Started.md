# Getting Started

This guide takes you from install to your first ethical analysis in about five minutes.

## 1. Install

Pick whichever method works for your setup:

```bash
# macOS / Linux
brew tap subversivesoftwareorg/tap
brew install conscience

# Any platform with Rust
cargo install conscience

# Or download a binary from:
# https://github.com/subversivesoftwareorg/conscience/releases
```

## 2. Check your setup

```bash
conscience setup
```

This shows a green ✓ or red ✗ for each integration, with directions to fix anything that's missing. The two most useful integrations are:

- **GitHub authentication** — needed for `examine`, `evaluate`, `authorship`, and `report github`. Easiest: install [GitHub CLI](https://cli.github.com/) and run `gh auth login`.
- **Claude Code logs** — appear automatically at `~/.claude/projects/` after your first Claude Code session. Needed for `reflect`, `attention`, `report ai`, and `report energy`.

Everything else (conscience.yaml, dashboard, GitHub Actions) is optional and can be added later.

## 3. Run your first analysis

If you have a GitHub repo you work on with AI tools:

```bash
cd ~/code/your-project
conscience examine --repo your-org/your-repo --project . --days 30
```

This produces three layers of output:
1. **Signals** — patterns detected in your data (contribution concentration, review gaps, AI dependency, token consumption, security concerns)
2. **Scorecard** — how signals map to the [[seven ethical principles|The Seven Principles]]
3. **Reflection questions** — data-enriched prompts for team discussion

If you only have Claude Code logs (no GitHub repo to analyze):

```bash
conscience examine --project .
```

If you only have a GitHub repo (no local AI logs):

```bash
conscience examine --repo your-org/your-repo --days 30
```

## 4. Try a retrospective

```bash
conscience reflect --interactive --project .
```

This walks through each reflection question one at a time. Type your answer (multi-line; blank line finishes), or press Enter to skip. At the end you get a session summary. Add `--json` to save it:

```bash
conscience reflect -i --project . --json > retro-$(date +%F).json
```

## 5. Enrich with conscience.yaml (optional)

Create a `conscience.yaml` in your project root to give conscience human context it can't get from data:

```yaml
project:
  name: "My Project"
  mission: "What this project is for"
  beneficiaries:
    - name: "Who benefits"
      description: "How"

team:
  size: 3
  learning_goals:
    - "What the team is trying to learn"
```

This enriches reflection questions with your stated mission and beneficiaries, and enables signals that check whether your conscience.yaml is being maintained. See [[Configuration]] for all options.

## What's next?

- [[Running a Team Retrospective]] — structured ethical reflection with your team
- [[Evaluating a Pull Request]] — check a single PR before merge
- [[Understanding Your Attention Patterns]] — see how you spend time across projects
- [[Command Reference]] — every command, every flag
