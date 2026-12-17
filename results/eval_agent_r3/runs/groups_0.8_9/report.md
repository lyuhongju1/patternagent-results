# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure, a dependence between g2 and g3. It appeared in both sort directions and held on the held-out data. The tests do not show its form, meaning whether g3 shifts g2's level or changes its spread. Other candidates did not hold on the held-out data. These include the single-column sorts, the g3-g1 link and the joint g1-g2 test. I found no evidence of row-order structure or of links involving cat, int or logn.

## Confirmed (2)

### S8: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are ordered by g2, the neighbouring g3 values are more alike than chance. So g2 and g3 are linked. The link held up on the held-out data.

- origin: survey
- exploration: 88.6 bits saved, p = 4.19e-43
- held-out: 28.6 bits saved, z = 4.57, p = 4.81e-06 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

When rows are ordered by g3, the g2 values show a pattern that shuffling g2 destroys. This is the same g2-g3 link seen from the other side. It also held up on the held-out data. The test does not say whether the link is in g2's level or its spread.

- origin: focused
- exploration: 91.5 bits saved, p = 2.45e-47
- held-out: 21.7 bits saved, z = 3.68, p = 2.36e-04 (threshold 1.67e-03)

## Failed confirmation (4)

- S2: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 4.00e-01)
- S3: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.23e-01)
- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.28e-01)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2']) (held-out p = 8.31e-01)
