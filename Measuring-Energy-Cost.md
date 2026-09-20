# Measuring Energy Cost

Conscience estimates the energy consumption (Wh) and CO2 emissions of your AI-assisted work, broken down by model, using published research.

## Quick version

```bash
conscience report energy --days 30          # current project
conscience report energy --days 30 --all    # every project on this machine
```

Sessions with no timestamp can't be placed in the window; they're excluded from the estimate and counted in the coverage line.

## What you get

A per-model breakdown showing sessions, tokens, estimated Wh with uncertainty ranges, and a total with:
- Estimated kWh
- Equivalent laptop-hours (at 60W)
- Blended efficiency (Wh per 1K output tokens)
- Estimated CO2 (when grid carbon intensity is configured)

## How the estimates work

No AI provider publishes official per-model energy data. Conscience uses third-party research to map each model to an energy tier:

| Tier | Example models | Wh/1K output | Uncertainty |
|------|---------------|-------------|-------------|
| Frontier | Claude Opus, GPT-4.5, o3 | 3.0 | ±100% |
| Large | Claude Fable/Sonnet, GPT-4o/4.1 | 1.5 | ±50% |
| Medium | Claude Haiku, GPT-4o-mini | 0.5 | ±50% |
| Small | GPT-4.1-nano, Gemini Flash | 0.15 | ±50% |
| Reasoning | o1, o3, extended thinking | 5.0 | ±150% |
| Unknown | Unrecognized models | 1.0 | ±200% |

Key ratios: output tokens cost ~5x input tokens; cache reads cost ~0.1x input tokens.

Sources: Jegham et al. 2025 (arXiv:2505.09598), mdodkins 2026, Patterson et al. 2025 (Joule), IEA 2025.

## Overriding coefficients

If you know better energy data for a model you use, override it in `conscience.yaml`:

```yaml
thresholds:
  energy:
    grid_carbon_intensity: 0.23  # kgCO2/kWh — EU average
    overrides:
      "my-custom-model":
        wh_per_1k_input: 0.5
        wh_per_1k_output: 2.0
```

Unset override fields keep the tier's default. See [[Configuration]] for all options.

## Honest-measurement caveats

- All figures are **estimates** based on third-party research. Actual energy depends on hardware, data center, batch size, and serving optimization (2-5x variation within a model class).
- Uncertainty ranges reflect measurement confidence, not precision.
- CO2 estimates compound two uncertainties (energy × grid intensity).
- The "laptop-hour equivalent" uses 60W as a round number for a developer laptop under load.

## Where energy appears elsewhere

Energy estimates also enrich:
- The **EnvironmentalCost signal** in `conscience examine` — "Significant token consumption" includes estimated Wh and laptop-hour equivalents
- The **proportionality reflection question** in `conscience reflect` — data context includes estimated energy alongside token counts

## Related

- [[Command Reference]] — full `report energy` flags
- [[Configuration]] — grid carbon intensity and model overrides
- [[The Seven Principles]] — the EnvironmentalCost principle (MH 101)
