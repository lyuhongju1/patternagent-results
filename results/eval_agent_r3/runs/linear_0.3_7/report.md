# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g1 is linked to some other column or columns. The held-out data did not confirm that the partner is g3, or any other specific column. The cluster results and the other g3 tests also failed to confirm. The row order shows no structure. g2, logn, int and cat show no reliable links to anything else.

## Confirmed (1)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

When rows are ordered by g1, the table compresses better than when g1 is shuffled against the other columns. So g1 is linked to at least one other column. The test does not say which column or what shape the link has. The follow-up that targeted g3 specifically did not hold on held-out data.

- origin: survey
- exploration: 143.1 bits saved, p = 1.24e-08
- held-out: 57.2 bits saved, z = 3.57, p = 3.56e-04 (threshold 2.00e-03)

## Failed confirmation (4)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.70e-02)
- S17: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['g2', 'g3', 'logn'],on=['int', 'g1', 'cat']) | permute_columns(cols=['int', 'g1', 'cat']) (held-out p = 3.38e-01)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 8.00e-01)
