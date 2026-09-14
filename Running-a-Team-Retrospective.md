# Running a Team Retrospective

Conscience can drive an ethical retrospective where team members answer data-enriched reflection questions about their AI-assisted work.

## Quick version

```bash
conscience reflect --repo your-org/your-repo --project ~/code/your-repo --interactive
```

## How it works

The `reflect` command generates questions grounded in the [[seven principles|The Seven Principles]] and enriched with real data from GitHub and AI session logs. Each question shows:

- The **principle** it addresses (e.g., Developer Growth, Equity of Benefit)
- The **source** citation from Magnifica Humanitas or the Leiden Declaration
- **Data context** — real numbers from your project (contributors, AI:Human ratios, token usage, merged PRs)
- The **question** itself

## Running interactively

```bash
conscience reflect -i --project .
```

For each question:
- **Type your answer** (multi-line: blank line finishes the answer)
- **Press Enter immediately** to skip a question
- **Ctrl-D** skips all remaining questions

At the end, you get a summary showing what you answered and what you skipped.

## Saving and sharing

Save the session as JSON for longitudinal tracking:

```bash
conscience reflect -i --json > retro-$(date +%F).json
```

View questions without answering (for preparation or sharing with the team beforehand):

```bash
conscience reflect --repo your-org/your-repo --project .
```

## Data sources

The more data you provide, the richer the questions:

| Flag | What it adds |
|------|-------------|
| `--repo your-org/repo` | Contributor count, merged PRs, PR titles, review comment density |
| `--project /path` | AI session count, AI:Human turn ratio, tools used, files touched |
| `conscience.yaml` present | Learning goals, beneficiaries, mission, revenue impact, monthly review |

All three are optional. With no data at all, `conscience reflect` still generates the questions — they stand on their own as discussion prompts.

## Tips for a team session

1. Run `conscience reflect --repo ... --project ...` ahead of time and share the questions
2. Have each team member run `conscience reflect -i --json` individually
3. Discuss the answers together, focusing on where people disagree
4. The questions that generate the most debate are usually the most valuable

## Related

- [[Command Reference]] — full `reflect` flags
- [[Configuration]] — `conscience.yaml` enriches the questions
- [[The Seven Principles]] — what each question is grounded in
