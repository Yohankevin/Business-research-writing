# Empirical Business Paper Workflow

## 1. Abstract

Use a compact sequence:

1. Research question and business phenomenon.
2. Theoretical or empirical gap.
3. Data and setting.
4. Identification or empirical design.
5. Main finding with direction and magnitude if available.
6. Contribution to theory, practice, or policy.

Avoid claims such as "this paper proves" unless the design is experimental or otherwise strongly causal.

## 2. Introduction

Recommended structure:

1. Phenomenon: why the issue matters for firms, managers, markets, platforms, investors, consumers, regulators, or organizations.
2. Gap: what prior literature has not resolved.
3. Challenge: why the question is hard to answer empirically or theoretically.
4. Setting and design: data, sample, shock, institutional context, or empirical strategy.
5. Findings: main result, mechanism, heterogeneity, and robustness.
6. Contributions: position against specific literature streams.

Contribution language should be precise:

- "We contribute to the literature on [stream] by showing [specific mechanism/evidence]."
- "Our setting allows us to distinguish [mechanism A] from [mechanism B]."
- "These findings extend [theory] by identifying [boundary condition]."

## 3. Theory and Hypotheses

Build each hypothesis with this chain:

1. Define the focal constructs.
2. Identify the theoretical lens.
3. Explain the mechanism.
4. Address counterarguments or boundary conditions.
5. State the hypothesis in testable form.

Hypothesis examples:

- "H1: Firms with higher [X] are associated with higher [Y]."
- "H2: The positive relationship between [X] and [Y] is stronger when [moderator] is high."
- "H3: [Mechanism variable] mediates the relationship between [X] and [Y]."

Use directional hypotheses only when theory supports a clear sign.

## 4. Data and Sample

Report:

- Data sources and coverage period.
- Sample construction steps.
- Exclusion criteria.
- Unit of observation.
- Final sample size.
- Industry, country, firm, platform, user, transaction, or panel structure.
- Matching or merging procedures.

Use a sample-selection paragraph when attrition or missingness may bias results.

## 5. Variables

For each key variable:

- Give conceptual definition.
- Give operational definition.
- State data source.
- Explain transformations such as logs, winsorization, standardization, lagging, or scaling.
- Cite prior literature if the measure is established.

For dependent variables, explain why the measure captures the theoretical outcome.

For independent variables, explain why the measure captures the construct rather than a proxy artifact.

## 6. Empirical Strategy

A model paragraph should include:

- Equation.
- Dependent variable.
- Main independent variable.
- Controls.
- Fixed effects.
- Error structure and clustering.
- Coefficient of interest.
- Identification assumption.

Template:

`Y_{i,t} = beta_0 + beta_1 X_{i,t-1} + gamma Controls_{i,t-1} + alpha_i + delta_t + epsilon_{i,t}`

Then write:

"The coefficient of interest is beta_1, which captures the association between [X] and [Y] after controlling for [controls], [unit] fixed effects, and [time] fixed effects. Standard errors are clustered at the [level] level to account for serial correlation within [unit]."

## 7. Results

Interpret results in this order:

1. Direction and statistical significance.
2. Economic magnitude.
3. Consistency with the hypothesis.
4. Theoretical interpretation.
5. Limits of interpretation.

Avoid simply repeating table entries. Explain what the pattern means.

## 8. Discussion and Conclusion

Discuss:

- What the evidence implies for theory.
- What managers, investors, policymakers, or platform designers can learn.
- Boundary conditions and limitations.
- Future research based on real constraints in the study.
