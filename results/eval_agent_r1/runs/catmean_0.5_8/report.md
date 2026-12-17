# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one reliable pattern: g3 is linked to the category label cat. The link held on held-out data. The reverse-direction check (sorting by cat and keeping g3) and the cluster-based result did not confirm. The data gives no evidence of structure in row order, and none for g2, logn or int. Whether int or g1 relate to g3 beyond the cat link is unresolved.

## Confirmed (3)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than it does when g3 is shuffled. g3 is tied to other columns in the table, so its values are not independent of the rest of each row.

- origin: survey
- exploration: 130.4 bits saved, p = 2.16e-18
- held-out: 103.4 bits saved, z = 6.84, p = 7.86e-12 (threshold 2.00e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are ordered by g3, the cat labels become more predictable. Neighbouring g3 values tend to share a category, so g3 and cat are linked. This held on the held-out data.

- origin: survey
- exploration: 142.3 bits saved, p = 4.54e-281
- held-out: 52.1 bits saved, z = 15.75, p = 7.13e-56 (threshold 2.00e-03)

### F28: sort_by(by=['g3'],keep=['cat', 'int', 'g1']) | permute_column(col=g3)

Ordering by g3 also helps compress cat, int and g1 together, compared with shuffling g3. This is most likely the same g3 and cat link seen above. The data does not show that int or g1 add anything of their own.

- origin: focused
- exploration: 206.7 bits saved, p = 4.01e-48
- held-out: 87.1 bits saved, z = 6.55, p = 5.60e-11 (threshold 2.00e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'logn', 'cat'],on=['g1', 'g3', 'int']) | permute_columns(cols=['g1', 'g3', 'int']) (held-out p = 6.15e-02)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 6.15e-02)
