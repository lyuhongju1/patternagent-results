# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 is tied to the other columns, so sorting by it helps compression. The specific partner column was not identified. The apparent cat-g3 link and the two-group structure in g2, g3 and logn were suggestive in the exploration part but did not meet the confirmation bar in held-out data, so I treat them as unconfirmed. No reliable row-order structure was found, and I found no clear link of int, g1 or g2 to the other columns.

## Confirmed (1)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Ordering the rows by g3 makes the table compress better than it does when g3 is shuffled. So g3 is linked to one or more of the other columns. The held-out part shows the same effect. The tests run here did not pin down which column it is linked to. Pairing g3 with g1, logn or g2 alone showed no clear gain.

- origin: survey
- exploration: 129.9 bits saved, p = 6.44e-10
- held-out: 57.7 bits saved, z = 3.60, p = 3.14e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S17: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.08e-02)
- S24: cluster(k=2,keep=['int', 'cat', 'g1'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 9.02e-03)
- F28: cluster(k=2,keep=['cat', 'logn', 'int', 'g1'],on=['g2', 'g3']) | permute_columns(cols=['g2', 'g3']) (held-out p = 1.23e-01)
