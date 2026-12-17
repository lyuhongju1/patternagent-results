# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust pattern: g1 and g3 are statistically dependent, and this held on the held-out data. The g1 sorting result is probably the same dependence. The g2-int lead and the all-columns g3 sort did not confirm. No other links were found for cat, logn, int, or row order. The form of the g1-g3 relationship (for example linear or curved) was not characterised.

## Confirmed (3)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. This means g1 is linked to at least one other column. The test does not say which column, and the g1-g3 finding is the likely source.

- origin: survey
- exploration: 207.4 bits saved, p = 9.17e-23
- held-out: 93.7 bits saved, z = 3.18, p = 1.45e-03 (threshold 1.67e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, neighbouring g1 values are similar. Shuffling g3 destroys this, so g3 and g1 are really related. The result held on the held-out data.

- origin: survey
- exploration: 231.5 bits saved, p < 1e-300
- held-out: 103.7 bits saved, z = 20.64, p = 1.26e-94 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1)

The same g1-g3 relationship appears when g1 is the column that is shuffled. The link holds whichever of the two columns is shuffled, so it is a genuine dependence between them and not a quirk of one column's distribution. It held on the held-out data.

- origin: focused
- exploration: 232.1 bits saved, p < 1e-300
- held-out: 105.6 bits saved, z = 23.32, p = 2.58e-120 (threshold 1.67e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S13: sort_by(by=['g2'],keep=['int']) | permute_column(col=g2) (held-out p = 1.00e+00)
- F28: sort_by(by=['g2'],keep=['int']) | permute_column(col=int) (held-out p = 9.85e-01)
