# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data looks mostly like independent columns with no row-order structure. One tentative, weak link between g2 and g3 was marked confirmed, but the effect is small and the held-out evidence is modest. The other candidates did not hold on the held-out part. No dependence involving cat, int or logn was found.

## Confirmed (1)

### S8: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Sorting rows by g2 and keeping g3 compressed differently from shuffles in which g2 was permuted. This hints at a link between g2 and g3. The evidence is weak, and the held-out part showed only a small effect, so treat it with caution.

- origin: survey
- exploration: 88.6 bits saved, p = 4.19e-43
- held-out: 28.6 bits saved, z = 4.57, p = 4.81e-06 (threshold 2.50e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 4.00e-01)
- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.23e-01)
- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.28e-01)
