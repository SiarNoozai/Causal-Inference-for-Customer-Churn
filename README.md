# Causal Inference for Customer Churn

A four-step causal analysis with [DoWhy](https://github.com/py-why/dowhy), and what happens when its
assumptions break.

**Siar Noorzai** — Fachbereich MND, Technische Hochschule Mittelhessen (THM Gießen)
`siar.noorzai@mnd.thm.de`

---

## The question

A subscription business gives some customers a **retention discount**. Does the discount actually
*cause* customers to stay, or do the customers who receive it simply differ from those who don't?

Marketing targets **loyal** customers, and loyal customers were already unlikely to churn. Tenure drives
both who gets the discount and who churns — textbook confounding. Comparing churn rates between the two
groups measures tenure as much as it measures the discount.

## What this repository contains

A single self-contained notebook that builds a synthetic customer base from a known structural causal
model, so the true treatment effect is known and every estimate can be graded against it.

| File | Contents |
|---|---|
| `causal_churn_analysis.ipynb` | The complete analysis — SCM, four-step pipeline, both assumption violations |
| `requirements.txt` | Pinned dependencies |
| `figures/` | Exported figures and result tables (regenerated on every run) |

## Results

Ground truth by construction: the discount reduces churn probability by exactly **8 percentage points**
(ATE = −0.08). All figures below are from `n = 20,000` customers, seed `42`.

| Scenario | Estimate | Relative error |
|---|---|---|
| True ATE (ground truth) | −0.0800 | — |
| Naive, unadjusted | −0.3454 | 331.7 % |
| **Four-step pipeline, correct** | **−0.0809** | **1.1 %** |
| Positivity violated | −0.0557 | 30.4 % |
| Exchangeability violated | −0.3454 | 331.7 % |

Adjusting for the confounder recovers the true effect to within about one percent. The naive comparison
overstates the discount's effectiveness roughly fourfold.

### The central finding

When the confounder is hidden from the model — the most common failure in practice, since the variable
often simply isn't in the database — the estimate is wrong by more than a factor of four, **and all
three of DoWhy's refutation tests still pass**:

| Refutation test | Original effect | New effect | p-value | Passed |
|---|---|---|---|---|
| Add a random common cause | −0.3454 | −0.3454 | 0.94 | ✔ |
| Replace treatment with a placebo | −0.3454 | 0.0005 | 0.94 | ✔ |
| Re-estimate on an 80 % subset | −0.3454 | −0.3458 | 0.92 | ✔ |

This is not a defect in DoWhy. Adding a *random* common cause cannot reveal a *systematic* one; a
placebo treatment collapses to zero whether or not the real estimate is confounded; and re-estimating on
a subset reproduces the same bias, because the bias is a property of the model rather than the sample.

Refutation tests check whether an analysis is internally consistent with its own stated assumptions.
They cannot check whether those assumptions are true. **Passing them is necessary, not sufficient.**

## Running it

```bash
pip install -r requirements.txt
jupyter notebook causal_churn_analysis.ipynb
```

Run all cells top to bottom. Runtime is roughly one minute; all randomness is seeded, so the numbers
above reproduce exactly.

## Method

The analysis follows the four-step process from Chapter 7 of Molak:

1. **Model** — encode assumptions as a DAG (`tenure → discount`, `tenure → churn`, `discount → churn`)
2. **Identify** — DoWhy finds a backdoor estimand symbolically, without touching the data
3. **Estimate** — linear regression on the backdoor adjustment set
4. **Refute** — random common cause, placebo treatment, and data subset tests

The assumption violations follow Chapter 8. Positivity and exchangeability are simulated with measured
consequences; modularity, SUTVA, and consistency are discussed in the notebook without simulation,
matching the depth at which the book itself treats them.

## Reference

A. Molak, *Causal Inference and Discovery in Python*. Birmingham, UK: Packt Publishing, 2023, ch. 7–8.
