# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Only one finding was confirmed: g1 is linked to some other column or columns in the table. I could not pin down which one. The specific g1–g3 link looked strong in exploration but did not replicate on held-out data, so it is not established. The data showed no confirmed row-order structure. It also showed no confirmed effects involving g2, logn, int or cat, and no confirmed cluster structure.

## Confirmed (1)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

When rows are sorted by g1, the table compresses better than it does after g1 is shuffled. So g1 is linked to at least one other column. This held on the held-out data. The test doesn't show which column g1 is linked to. The narrower g1–g3 tests did not hold up on held-out data.

- origin: survey
- exploration: 143.1 bits saved, p = 1.24e-08
- held-out: 57.2 bits saved, z = 3.57, p = 3.56e-04 (threshold 1.67e-03)

## Failed confirmation (5)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.70e-02)
- S17: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['g2', 'g3', 'logn'],on=['int', 'g1', 'cat']) | permute_columns(cols=['int', 'g1', 'cat']) (held-out p = 3.38e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 2.46e-01)
- F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3) (held-out p = 8.31e-01)
