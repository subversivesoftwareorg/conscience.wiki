# Conscience

A CLI tool for evaluating the impact of AI-assisted work — measuring not just velocity and output, but whether AI is serving human flourishing.

Conscience asks the question posed by Pope Leo XIV in *Magnifica Humanitas*: **"Does AI make human life on earth 'more human' in every aspect of that life?"**

## Install

```bash
# macOS / Linux via Homebrew
brew tap subversivesoftwareorg/tap
brew install conscience

# From crates.io
cargo install conscience

# Prebuilt binaries
# https://github.com/subversivesoftwareorg/conscience/releases
```

## First Steps

```bash
# See what's configured and what needs setting up
conscience setup

# Run your first ethical analysis
conscience examine --project .
```

See the [[Getting Started]] guide for a complete walkthrough.

## Documentation

| I want to... | Go to... |
|---|---|
| Set up conscience for the first time | [[Getting Started]] |
| Run a team retrospective | [[Running a Team Retrospective]] |
| Evaluate a pull request | [[Evaluating a Pull Request]] |
| Understand my attention patterns | [[Understanding Your Attention Patterns]] |
| Measure energy consumption | [[Measuring Energy Cost]] |
| Set up CI/CD analysis | [[Setting Up CI-CD]] |
| Push results to a dashboard | [[Tracking Trends with a Dashboard]] |
| Look up a specific command | [[Command Reference]] |
| Configure conscience.yaml and thresholds | [[Configuration]] |
| Understand the ethical framework | [[The Seven Principles]] |
| Understand security signal detection | [[Security Signals]] |
