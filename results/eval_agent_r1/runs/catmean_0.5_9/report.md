# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust structure: g3 is tied to the category column cat. Both confirmed findings point to this link. We did not find reliable links between g2 or logn and cat or the other columns. We found no reliable link involving g1 or int, and no row-order structure. The cluster-based joint patterns did not hold on held-out data.

## Confirmed (2)

### S6: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the table by g3 makes the other columns compress better than when g3 is shuffled. So g3 is linked to at least one other column. The category column is the most likely partner, given the cat and g3 finding.

- origin: survey
- exploration: 304.8 bits saved, p = 5.00e-33
- held-out: 103.4 bits saved, z = 5.19, p = 2.08e-07 (threshold 2.00e-03)

### S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The g3 values differ by category. Once rows are grouped by cat, g3 compresses much better than when cat labels are shuffled. So cat carries real information about g3, for example through a different typical level or spread per category.

- origin: survey
- exploration: 197.3 bits saved, p < 1e-300
- held-out: 39.2 bits saved, z = 7.14, p = 9.33e-13 (threshold 2.00e-03)

## Failed confirmation (3)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 9.27e-03)
- S25: cluster(k=4,keep=['int', 'cat', 'g1'],on=['g2', 'logn', 'g3']) | permute_columns(cols=['g2', 'logn', 'g3']) (held-out p = 3.38e-01)
- S26: cluster(k=4,keep=['g2', 'logn', 'g3'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 6.46e-01)
