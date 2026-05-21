# Business Research Writing

`Business-research-writing` is a Codex skill for business-school academic writing, especially empirical research papers in management, accounting, finance, marketing, operations, strategy, entrepreneurship, information systems, and adjacent social-science fields.

It adapts the general AI research-writing workflow into a business-paper workflow centered on theory, hypotheses, data, econometric identification, robustness checks, endogeneity, economic significance, and reviewer response.

## What It Helps With

- Abstracts and introductions
- Theory and hypothesis development
- Literature positioning
- Data and variable descriptions
- Empirical strategy and model equations
- Results interpretation
- Robustness checks and endogeneity discussion
- Tables, figures, and notes
- Reviewer simulation and rebuttal writing
- Chinese-to-English business research translation

## How to Use

Invoke the skill in Codex:

```text
Use $business-research-writing to polish my empirical strategy section.
```

Examples:

```text
Use $business-research-writing to revise this hypothesis development section for a management journal.
```

```text
Use $business-research-writing to check whether my DiD identification paragraph overclaims causality.
```

```text
Use $business-research-writing to translate this Chinese accounting paper abstract into journal-style English.
```

## Structure

- `SKILL.md`: main skill instructions.
- `references/`: detailed guidance for empirical business papers.
- `templates/`: reusable paper, hypothesis, empirical strategy, robustness, and reviewer response templates.
- `agents/openai.yaml`: UI metadata for Codex skill discovery.

## Suggested Workflow

1. Start with `templates/empirical_paper_outline.md`.
2. Draft theory and hypotheses with `templates/hypothesis_development.md`.
3. Write the model using `templates/empirical_strategy.md`.
4. Check robustness and endogeneity with `templates/robustness_checklist.md`.
5. Use the skill to polish each section and simulate reviewer concerns.
