# Misconception Taxonomy (Introductory Statistics)

The five misconception categories used in this notebook are drawn from the
statistics-education literature. They are not exhaustive; they were chosen
because (a) they are well-documented, (b) they appear at high frequency in
introductory courses across institutions, and (c) they are usefully distinct
from each other.

For a fuller catalogue see Castro Sotos, Vanhoof, Van den Noortgate, &
Onghena (2007), *How confident are students in their misconceptions about
hypothesis tests?*, and Garfield & Ben-Zvi (2008), *Developing Students'
Statistical Reasoning*.

| Code | Short name | Description | Typical surface signal |
|---|---|---|---|
| `M1_p_value_inversion` | p-value inversion | Interpreting a p-value as P(H0 \| data) instead of P(data \| H0). | Phrases like "97% chance the drug works", "3% chance H0 is true". |
| `M2_correlation_causation` | correlation → causation | Inferring causation from observational correlation without warrant. | "X causes Y" when only association was reported; ignoring confounders. |
| `M3_ci_bayesian` | CI as Bayesian | Treating a frequentist 95% CI as "95% probability the true parameter is in this interval". | "There's a 95% chance the mean is between A and B." |
| `M4_ignore_base_rate` | base-rate neglect | Reasoning about conditional probability while ignoring the prior. | "The test is 99% accurate so 99% chance you have the disease." |
| `M5_significance_eq_importance` | significance = importance | Treating statistical significance as practical importance. | Inferring large/important effects directly from small p-values; ignoring effect size. |

Two non-misconception labels are also used:

| Code | Description |
|---|---|
| `CORRECT` | Substantively correct, regardless of phrasing. |
| `OTHER` | Wrong or off-topic, but does not match any listed misconception. |

## Notes on use

- A single response can express more than one misconception. The naive
  classifier in the notebook returns the top match only; a production system
  should support multi-label output.
- Surface phrasing is a strong but imperfect signal. Some students arrive at
  the correct interpretation through informal language; some arrive at the
  wrong one through superficially correct language. The notebook's failure
  cases illustrate both directions.
