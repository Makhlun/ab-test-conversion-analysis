# A/B Test: Low-Balance Reminder → First-Payment Conversion

🇬🇧 English | [🇺🇦 Українська](README.uk.md)

End-to-end analysis of an A/B test for a credit-based product: does a pinned
"less than 5 credits left" reminder increase conversion to first payment?
The notebook covers the full workflow an analyst owns — **test design, validity
checks, statistical evaluation, and a ship/no-ship decision.**

> **Data:** synthetic dataset, not redistributed. The notebook expects two CSVs
> in `source/` (see [data/README.md](data/README.md) for the schema).

## Hypothesis
A pinned reminder shown to engaged users (those who spent ≥15 credits) increases
conversion to first payment.

- **Primary metric:** conversion to first payment (baseline 5.45%)
- **Guardrail (health) metric:** share of users who spend ≥15 credits
- **MDE:** 10% relative lift · **α** = 0.05 · **power** = 80%

## Approach
1. **Data quality** — nulls, type parsing, date-ordering sanity (no payments/reminders before registration).
2. **Test design (Part 1)** — baseline CR, daily-registration volume, conversion-lag CDF → required sample size and test duration.
3. **Validity checks (Part 2)** — Sample Ratio Mismatch (chi²), and **leakage detection** (control users who received the reminder).
4. **Evaluation** — two-proportion z-test, 95% confidence interval, Mann-Whitney on time-to-pay, guardrail z-test.
5. **Effect decomposition** — CR among trigger-reaching users, reminder delivery rate, daily 7-day moving-average trend.

## Key results
| Metric | Control | Test | Result |
|---|---|---|---|
| Conversion to first payment | 5.60% | 5.96% | **+0.36pp / +6.37% relative** |
| Statistical significance | — | — | z = 2.70, **p = 0.0068** |
| 95% CI (absolute lift) | — | — | **[+0.10pp, +0.62pp]** — excludes 0 |
| Guardrail (≥15 credits) | 41.03% | 41.27% | no harm (p = 0.38) |
| Time to first payment | 0.6d | 0.7d | no difference (Mann-Whitney p = 0.72) |

**Decision: ship.** The reminder lifts conversion with no harm to engagement.

**Additional findings**
- Sample size needed ≈ **28.5k per group** → ~8–10 days to collect + ~7-day
  observation window (only ~75% of payments happen within 7 days of registration)
  → **recommended test length ~15–17 days.**
- Only ~58% of users who reached the trigger actually received the reminder —
  a **delivery/implementation gap worth fixing.**
- Among trigger-reaching users the lift doubles (+0.76pp), so the headline CR
  understates the true effect (diluted by users who never saw the banner).

## Tech
Python · pandas · NumPy · statsmodels · SciPy · matplotlib

## Run
```bash
pip install pandas numpy statsmodels scipy matplotlib seaborn
# place the two CSVs in source/ (see data/README.md)
jupyter notebook ab_test_analysis.ipynb
```
