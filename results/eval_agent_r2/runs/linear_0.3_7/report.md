# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Only one finding was confirmed: g1 is linked to the other columns. The test does not show which column it is linked to. The specific g1–g3 link seen in exploration did not replicate on held-out data, so it may be chance. I found no sign of row-order structure. g2, logn, int and cat show no reliable links.

## Confirmed (1)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

When rows are sorted by g1, the table compresses better than it does after g1 is shuffled on its own. This means g1 is linked to at least one other column. The test does not say which column. A direct g1–g3 link did not hold up on the held-out data.

- origin: survey
- exploration: 143.1 bits saved, p = 1.24e-08
- held-out: 57.2 bits saved, z = 3.57, p = 3.56e-04 (threshold 1.67e-03)

## Failed confirmation (5)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.70e-02)
- S17: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['g2', 'g3', 'logn'],on=['int', 'g1', 'cat']) | permute_columns(cols=['int', 'g1', 'cat']) (held-out p = 3.38e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 3.38e-01)
- F28: sort_by(by=['g1'],keep=['g3']) | permute_columns(cols=['g3']) (held-out p = 9.41e-01)
