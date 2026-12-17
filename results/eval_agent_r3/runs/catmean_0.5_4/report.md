# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one clear structure: g3 depends on the category column cat. The other confirmed results appear to be this link seen through different transforms. The tests found no link from g1 or logn to g3 within a category, and no pattern in row order. They also found no clear links among the remaining columns. I did not test whether the cat-g3 link is a shift in level or a change in spread, so the report does not say which it is.

## Confirmed (5)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by cat makes the whole table compress better than when cat is shuffled. The category is tied to the other columns. The survey points to g3 as the main one.

- origin: survey
- exploration: 215.1 bits saved, p = 1.84e-25
- held-out: 70.2 bits saved, z = 3.11, p = 1.88e-03 (threshold 2.00e-03)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 compresses better than sorting by a shuffled g3. g3 is linked to the other columns, or has an uneven shape of its own that sorting exploits. The test does not separate these two explanations.

- origin: survey
- exploration: 202.4 bits saved, p = 9.13e-21
- held-out: 76.3 bits saved, z = 4.84, p = 1.32e-06 (threshold 2.00e-03)

### S8: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The g3 values depend on the category. Grouping rows by cat makes g3 noticeably more compressible, so g3 sits at different levels or spreads in different categories. This is the clearest and strongest finding.

- origin: survey
- exploration: 166.0 bits saved, p = 3.12e-240
- held-out: 46.1 bits saved, z = 7.34, p = 2.18e-13 (threshold 2.00e-03)

### S23: cluster(k=2,keep=['g3', 'int', 'g2'],on=['cat', 'logn', 'g1']) | permute_columns(cols=['cat', 'logn', 'g1'])

Grouping rows by similarity in cat, logn and g1 puts rows with similar g3, int and g2 together. This is most likely the cat-g3 link showing up again, not a separate pattern.

- origin: survey
- exploration: 179.9 bits saved, p = 2.18e-43
- held-out: 90.1 bits saved, z = 7.37, p = 1.69e-13 (threshold 2.00e-03)

### S24: cluster(k=2,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2'])

Grouping rows by similarity in g3, int and g2 puts rows with similar cat, logn and g1 together. This is the same cat-g3 link seen from the other direction.

- origin: survey
- exploration: 140.2 bits saved, p = 4.13e-20
- held-out: 68.4 bits saved, z = 6.58, p = 4.65e-11 (threshold 2.00e-03)

## Failed confirmation (0)

(none)
