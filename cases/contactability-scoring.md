# 01 · Contactability scoring

[← Back to portfolio](../README.md) · [Русский](./contactability-scoring.ru.md)

![Contactability scoring](../assets/scoring.svg)

**Domain:** lead generation / CRM analytics  
**Status:** historical work case; no employer data or source code included  
**Tools:** Python, PostgreSQL, logistic regression, one-hot encoding

## Business problem

Outbound teams need to prioritize leads with a higher chance of successful contact. Repeated unsuccessful calls consume time and operational resources.

## Approach

1. Build phone-day observations from historical call records.
2. Compare candidate encoded feature combinations using rolling, time-based validation rather than a random split.
3. Select a compact model that balances ranking quality and operational simplicity.
4. Evaluate both general discrimination and lift in the highest-ranked contacts.

The selected model used a compact set of inputs: source, phone prefix (DEF code) and phone region. The output was a contactability score rather than a guaranteed outcome.

## Evaluation

The model was evaluated on held-out phone-day observations with ROC-AUC, PR-AUC and lift for the highest-ranked contacts. This approach supported model selection and prioritization. Internal dataset sizes and numerical outcomes are omitted.

## What this case demonstrates

- Business-oriented feature selection and model evaluation.
- Time-aware validation and a ranking metric linked to operational capacity.
- A practical connection between data engineering, machine learning and business decisions.

## Reproducibility

The underlying CRM records and production code are not distributable here. A separate public demonstration can recreate the evaluation workflow on synthetic phone-day observations; its metrics would be reported independently.
