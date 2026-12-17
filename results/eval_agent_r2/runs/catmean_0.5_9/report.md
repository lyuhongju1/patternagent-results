# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a link between the category column and g3: g3 differs across category levels. The cluster-based findings did not hold on held-out data. The data showed no clear evidence that int, g1, g2 or logn are linked to cat or g3, or of row-order structure. Absence of evidence in a limited set of tests is not proof of absence.

## Confirmed (2)

### S6: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to other columns, and the cat column is the likely source. This held on the held-out data.

- origin: survey
- exploration: 304.8 bits saved, p = 5.00e-33
- held-out: 103.4 bits saved, z = 5.19, p = 2.08e-07 (threshold 2.00e-03)

### S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The category label (cat) is linked to g3. Grouping rows by cat makes g3 values more predictable than when cat is shuffled, so g3 differs between category levels. This held on the held-out data.

- origin: survey
- exploration: 197.3 bits saved, p < 1e-300
- held-out: 39.2 bits saved, z = 7.14, p = 9.33e-13 (threshold 2.00e-03)

## Failed confirmation (3)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 9.27e-03)
- S25: cluster(k=4,keep=['int', 'cat', 'g1'],on=['g2', 'logn', 'g3']) | permute_columns(cols=['g2', 'logn', 'g3']) (held-out p = 3.38e-01)
- S26: cluster(k=4,keep=['g2', 'logn', 'g3'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 6.46e-01)
