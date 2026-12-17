# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One confirmed finding: g1 and g3 are linked. The other related tests pointed the same way but did not reach confirmation on held-out data. No evidence was found for structure in row order or for links involving logn, int, cat or g2. The shape of the g1–g3 relation was not characterised.

## Confirmed (1)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

When rows are ordered by g3, the g1 column compresses better than it does after g1 is shuffled on its own. So g1 and g3 are linked: rows with similar g3 have similar g1 values. The result held on the held-out data. The test does not say whether the link is linear or has some other shape.

- origin: focused
- exploration: 88.5 bits saved, p = 6.18e-56
- held-out: 36.4 bits saved, z = 7.06, p = 1.68e-12 (threshold 2.50e-03)

## Failed confirmation (3)

- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.23e-01)
- F27: sort_by(bins=8,by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.54e-01)
