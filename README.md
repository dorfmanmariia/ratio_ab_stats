# Ratio metrics in A/B testing

A simulation study of two issues in ratio metric estimation: bias from linearizing both groups at the control point and underestimated variance after centering covariates on an estimated control mean.

## Results

### Linearization

When the experiment changes the denominator, a common control anchor can distort the estimated absolute ratio effect. Group-specific anchors recover the difference of sample ratios without this additional source of bias.

![Linearization bias](figures/en/02_linearization_bias.png)

### Covariate adjustment

Centering pre-period covariates at their estimated control means introduces uncertainty that the conventional regression sandwich does not account for in the ratio effect. We compare the conventional estimate with an influence-function correction.

![Standardized sampling errors](figures/en/11_standardized_errors.png)

Empirical coverage of nominal 95% confidence intervals in the illustrative stress-test scenario (2,000 simulations per sample size):

| Users | Conventional sandwich | Corrected sandwich |
| ---: | ---: | ---: |
| 100,000 | 86.85% | 95.20% |
| 1,000,000 | 87.90% | 94.85% |

## Reproduce the experiments

```bash
python -m pip install -r requirements.txt
jupyter lab ratio_metrics.ipynb
```

Run all cells from the repository root. The notebook generates the data, runs the simulations, and saves the figures and summary tables. No external data or internal platform dependencies are required.

## Repository structure

- [`ratio_metrics.ipynb`](ratio_metrics.ipynb) — methods, derivations, simulations and plots
- [`figures/en/`](figures/en/) — 12 figures in English (PNG)
- [`figures/ru/`](figures/ru/) — the same figures in Russian
- [`results/`](results/) — Monte Carlo summaries in CSV format

The experiments use synthetic Gaussian data, a single stratum and independent buckets. They illustrate statistical mechanisms rather than benchmark a production implementation. The regression experiment uses a deliberately large effect and strong pre-period covariates to make the variance problem visible.
