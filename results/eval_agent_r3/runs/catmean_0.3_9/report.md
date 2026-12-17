# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 has a real link to the rest of the table. The partner column is not pinned down. The cat link looked strong in exploration but was only weakly supported on the held-out part and was not confirmed. The two-cluster structure in g2, g3 and logn also failed confirmation. Nothing was found for row order, int, g1 or logn.

## Confirmed (1)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than when g3 is shuffled against the other columns. So g3 is linked to one or more of the other columns. The exploration-phase follow-ups pointed to the category column as the partner. That specific link did not hold up on the held-out part, so which column g3 is tied to is not settled.

- origin: survey
- exploration: 129.9 bits saved, p = 6.44e-10
- held-out: 57.7 bits saved, z = 3.60, p = 3.14e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S17: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.08e-02)
- S24: cluster(k=2,keep=['int', 'cat', 'g1'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 9.02e-03)
- F29: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 2.53e-02)
