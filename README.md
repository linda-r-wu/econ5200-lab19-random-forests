[README (1).md](https://github.com/user-attachments/files/35997724/README.1.md)
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

I compared models for predicting California house values and examined what feature importance and SHAP can tell me about their predictions.

## Methodology

- I fixed a comparison that scored the random forest on training data while scoring the other models on test data.
- I compared a single tree, Ridge and random forest on the same test rows.
- I compared impurity-based and permutation importance and explained why neither establishes a causal effect.
- I tuned the forest using cross-validation and compared its test performance with XGBoost.
- I used SHAP values to examine which features contributed most to XGBoost's predictions.
- I wrote a prompt for an AI-generated SHAP summary function and checked its numbers, feature order and chart across three runs.

## Key Findings

The analyst reported a random forest R² of **0.9735**, but that was its training score. Its test R² was **0.8046**, compared with **0.6228** for the single tree and **0.5759** for Ridge.

Tuning increased the forest's test R² to **0.8094**, while XGBoost performed best at **0.8339**.

MedInc ranked first in the forest's MDI and permutation importance, but **Latitude** had the largest mean absolute SHAP value for XGBoost at **0.5241**. I found that importance depends on the model and how it is measured, and it does not show what would happen if a policymaker changed a feature.

I stopped after **one round** with the AI function because all **16 numbers** and the feature order matched in each of the three checks, including renamed columns and a random forest. The chart also matched Part 3's overall patterns.
