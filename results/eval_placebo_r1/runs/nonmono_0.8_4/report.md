# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data look mostly like independent columns. Two weak, marginal hints involve g3 (a possible link with the other columns, and with g1). The held-out evidence for both is thin. I found no clear evidence of row-order structure, group effects from cat or int, or a logn–g2 link. The follow-up tests did not support those.

## Confirmed (2)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 gave a small compression gain over shuffles of g3. I read this as a weak hint of a link between g3 and the other columns. I would not rely on it, because the held-out part showed only a weak, unconvincing effect.

- origin: survey
- exploration: 151.7 bits saved, p = 1.53e-29
- held-out: 84.2 bits saved, z = 5.69, p = 1.26e-08 (threshold 3.33e-03)

### S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking only at g1 gave a slight gain on the held-out part. It is a possible but very weak link between g3 and g1. The evidence is thin and it may well be chance.

- origin: survey
- exploration: 241.3 bits saved, p < 1e-300
- held-out: 92.2 bits saved, z = 16.10, p = 2.49e-58 (threshold 3.33e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.62e-01)
