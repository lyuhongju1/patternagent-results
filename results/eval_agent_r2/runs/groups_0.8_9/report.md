# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed structure is a dependence between g2 and g3, seen from both sort directions. The data do not support a confirmed role for g1, cat, int or logn, and they show no row-order structure. The single-column sort results, the g3–g1 link and the joint test of g2 against g3 and g1 did not confirm. The g2–g3 link is probably nonlinear or scale-related, but its exact form was not characterised.

## Confirmed (2)

### S8: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are ordered by g2, the neighbouring g3 values are more alike than chance. g2 and g3 are linked, and the link held on the held-out data.

- origin: survey
- exploration: 88.6 bits saved, p = 4.19e-43
- held-out: 28.6 bits saved, z = 4.57, p = 4.81e-06 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

When rows are ordered by g3, g2 values also line up better than chance. This is the same g2–g3 dependence seen from the other direction, and it held on the held-out data.

- origin: focused
- exploration: 91.5 bits saved, p = 2.45e-47
- held-out: 21.7 bits saved, z = 3.68, p = 2.36e-04 (threshold 1.67e-03)

## Failed confirmation (4)

- S2: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 4.00e-01)
- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.23e-01)
- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.28e-01)
- F28: sort_by(by=['g2'],keep=['g3', 'g1']) | permute_columns(cols=['g3', 'g1']) (held-out p = 9.80e-03)
