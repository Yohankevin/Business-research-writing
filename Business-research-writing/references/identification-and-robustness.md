# Identification and Robustness Writing

## Identification Principles

Business papers often face omitted variables, reverse causality, measurement error, simultaneity, sample selection, and unobserved heterogeneity. Address these issues explicitly.

Use causal language only when the empirical design supports it:

- Randomized experiment: causal language is usually appropriate.
- Difference-in-differences: causal language depends on parallel trends and no simultaneous shocks.
- Instrumental variables: causal language depends on relevance, exclusion restriction, and monotonicity if applicable.
- Regression discontinuity: causal language depends on no manipulation around the cutoff.
- Event study: causal language depends on shock exogeneity and pre-trend evidence.
- Observational panel regressions: prefer associational language unless design is unusually strong.

## Common Endogeneity Threats

### Omitted Variables

State what omitted factor could affect both X and Y. Explain how fixed effects, controls, research design, or sensitivity tests address it.

### Reverse Causality

Explain whether Y could influence X. Use lagged independent variables, shocks, event timing, or design logic when appropriate.

### Measurement Error

Discuss whether proxies capture the theoretical construct. Use alternative measures when possible.

### Selection Bias

Explain how sample construction may select non-random observations. Consider Heckman models, propensity score matching, entropy balancing, or explicit scope conditions.

## Difference-in-Differences

Minimum writing elements:

- Treatment and control groups.
- Treatment timing.
- Outcome variable.
- Fixed effects.
- Parallel trends evidence.
- No simultaneous confounding events.
- Event-study or dynamic treatment effects if available.

Suggested wording:

"The identifying assumption is that, absent [treatment], treated and control units would have followed parallel trends in [outcome]. We assess this assumption using pre-treatment event-time coefficients."

## Instrumental Variables

Minimum writing elements:

- Instrument definition.
- Relevance logic.
- Exclusion restriction logic.
- First-stage results.
- Weak-instrument diagnostics when available.
- Remaining concerns.

Suggested wording:

"The instrument should affect [Y] only through its effect on [X]. This exclusion restriction would be violated if [instrument] directly changes [Y] through [alternative channel]. We address this concern by [test/design]."

## Robustness Tests

Explain each robustness test as a threat addressed:

- Alternative dependent variable: construct validity.
- Alternative independent variable: measurement validity.
- Additional controls: omitted variables.
- Fixed effects: unobserved heterogeneity.
- Lag structure: reverse causality.
- Placebo outcome: spurious relationship.
- Placebo treatment: design validity.
- Matched sample: covariate imbalance.
- Excluding special periods or industries: outliers and scope.
- Winsorization changes: influential observations.
- Cluster alternatives: inference robustness.

Avoid saying only "results remain robust." State what changes and what does not.

## Economic Significance

Always try to translate coefficients into meaningful terms:

- One-standard-deviation increase in X.
- Moving from the 25th to 75th percentile.
- Percentage change for log outcomes.
- Dollar value, market share, productivity, probability, or adoption-rate effect.

Template:

"Economically, a one-standard-deviation increase in [X] is associated with a [N]% change in [Y], equivalent to [business interpretation]."
