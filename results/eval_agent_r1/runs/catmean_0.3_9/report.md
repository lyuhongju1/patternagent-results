# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 has a link to other columns in the table. The tests did not show which column it is linked to. Several other candidates, including links between cat and g3 and a two-group structure in g2, g3 and logn, were not confirmed on the held-out data. They saved bits in exploration but did not hold up, so they should be treated as unresolved. The int, g1 and logn columns showed no clear structure, and neither did row order.

## Confirmed (1)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than it does after g3 is shuffled. So g3 is linked to one or more of the other columns. The held-out data showed the same effect. The tests don't show which column it is linked to.

- origin: survey
- exploration: 129.9 bits saved, p = 6.44e-10
- held-out: 57.7 bits saved, z = 3.60, p = 3.14e-04 (threshold 2.00e-03)

## Failed confirmation (4)

- S17: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.08e-02)
- S24: cluster(k=2,keep=['int', 'cat', 'g1'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 9.02e-03)
- F28: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 9.23e-02)
- F29: cluster(k=2,keep=['cat'],on=['g2', 'g3']) | permute_columns(cols=['g2', 'g3']) (held-out p = 9.12e-03)
