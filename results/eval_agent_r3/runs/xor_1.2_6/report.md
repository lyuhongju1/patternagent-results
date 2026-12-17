# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One pattern was confirmed: g2 is tied to the combination of g1 and g3. The variant that also clustered on int was not confirmed on held-out data. No evidence was found for row-order structure, or for links of logn, cat or int to the other columns. The exact functional form of the g2 link was not identified.

## Confirmed (1)

### F30: cluster(k=3,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

g2 depends jointly on g1 and g3. Rows grouped by similar g1 and g3 values also have more similar g2 values than chance would give. The pattern held on the held-out data. Single-column sorts did not show it, so the link probably involves the two columns together, for example an interaction or a nonlinear relationship. The test does not give the exact form.

- origin: focused
- exploration: 55.5 bits saved, p = 2.65e-21
- held-out: 17.9 bits saved, z = 3.66, p = 2.57e-04 (threshold 5.00e-03)

## Failed confirmation (1)

- F27: cluster(k=4,keep=['g2'],on=['int', 'g3', 'g1']) | permute_columns(cols=['int', 'g3', 'g1']) (held-out p = 1.54e-01)
