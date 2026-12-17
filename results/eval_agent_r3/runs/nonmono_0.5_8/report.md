# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 is linked to other columns in the table. The specific link to g1 was strong in exploration but did not confirm on held-out data, so it is suggestive only. No evidence was found for row-order structure, or for structure involving cat, int, logn or g2.

## Confirmed (1)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the whole table compress better than it does after shuffling g3. So g3 is linked to one or more of the other columns. This held on the held-out data. The test does not say which column it is linked to. The follow-up tests that pointed to g1 did not all hold up on held-out data.

- origin: survey
- exploration: 151.6 bits saved, p = 4.28e-09
- held-out: 55.8 bits saved, z = 3.40, p = 6.85e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.28e-03)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F28: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2']) (held-out p = 2.33e-02)
