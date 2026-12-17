# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Summary: The data looks mostly like independent columns with no row-order structure. Two results were confirmed, but both are weak and inconsistent in direction between exploration and held-out parts, so they should be treated with caution. No reliable link was found for int, cat or logn with the other columns, and the targeted follow-up tests found nothing.

## Confirmed (2)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 and compressing the whole table was flagged as a pattern and passed the held-out check. The exploration part saved bits against the shuffles, but the held-out part did not. I read this as a weak, unreliable result and would not claim g1 organises the other columns.

- origin: survey
- exploration: 207.4 bits saved, p = 9.17e-23
- held-out: 93.7 bits saved, z = 3.18, p = 1.45e-03 (threshold 2.50e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 and looking at g1 was flagged and passed the held-out check. The direction of the effect is not clear: it saved fewer bits than shuffles in the exploration part and slightly more in the held-out part. The evidence for a real link between g3 and g1 is weak and inconsistent.

- origin: survey
- exploration: 231.5 bits saved, p < 1e-300
- held-out: 103.7 bits saved, z = 20.64, p = 1.26e-94 (threshold 2.50e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S13: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
