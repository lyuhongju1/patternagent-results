# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one reproducible structure: g3 is linked to the category column. Category labels cluster by g3 value, and this held on the held-out data. The reverse view, sorting by category and keeping g3, did not confirm, though it pointed the same way. The cluster-based lead did not confirm either. I found no reliable links among g1, g2, logn and int, and no row-order structure. Absence of detection here does not prove absence of structure.

## Confirmed (2)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

When rows are sorted by g3, the table compresses better than it does when g3 is shuffled. g3 is therefore linked to at least one other column, since shuffling it breaks that link. The test does not say which column.

- origin: survey
- exploration: 130.4 bits saved, p = 2.16e-18
- held-out: 103.4 bits saved, z = 6.84, p = 7.86e-12 (threshold 2.50e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are sorted by g3 and only the category column is kept, the category labels fall into runs along g3. Shuffling g3 destroys these runs. So the category depends on the value of g3: some categories tend to occur at low g3 and others at high g3.

- origin: survey
- exploration: 142.3 bits saved, p = 4.54e-281
- held-out: 52.1 bits saved, z = 15.75, p = 7.13e-56 (threshold 2.50e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'logn', 'cat'],on=['g1', 'g3', 'int']) | permute_columns(cols=['g1', 'g3', 'int']) (held-out p = 6.15e-02)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 6.15e-02)
