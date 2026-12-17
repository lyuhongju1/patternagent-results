# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks like mostly independent columns. I found no clear relationship between columns and no row-order structure. The three confirmed results are weak and have unclear meaning: two show only slight gains from sorting by g3 or g1, and one is in the wrong direction. Targeted checks of g2 against g1 and against the cat and int groups found nothing. I cannot rule out small effects, but nothing here is strong evidence of a real pattern.

## Confirmed (3)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 and compressing the whole table did slightly better than the same operation on a shuffled g3. The effect is weak and probably reflects how the sort interacts with the shuffle comparison, not a clear relationship between g3 and the other columns. Treat it with caution.

- origin: survey
- exploration: 480.6 bits saved, p = 3.41e-88
- held-out: 111.6 bits saved, z = 9.33, p = 1.01e-20 (threshold 1.25e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 and compressing the whole table did slightly better than with a shuffled g1. The effect is weak and held up only marginally in the held-out part. It does not point to a specific relationship between g1 and any other column.

- origin: survey
- exploration: 457.4 bits saved, p = 6.94e-92
- held-out: 199.5 bits saved, z = 12.32, p = 7.11e-35 (threshold 1.25e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and keeping only g1 gave an unusual comparison against shuffles, but in the opposite direction to a real pattern. The sorted data compressed slightly worse than the shuffles, so this is not evidence that g1 depends on g3.

- origin: survey
- exploration: 371.6 bits saved, p < 1e-300
- held-out: 116.0 bits saved, z = 19.32, p = 3.32e-83 (threshold 1.25e-03)

## Failed confirmation (5)

- S5: sort_by(by=['g2']) | permute_column(col=g2) (held-out p = 1.52e-03)
- S10: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 5.85e-01)
- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 3.37e-01)
- S26: cluster(k=4,keep=['g3', 'int', 'g1'],on=['logn', 'g2', 'cat']) | permute_columns(cols=['logn', 'g2', 'cat']) (held-out p = 1.15e-02)
- F27: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g2) (held-out p = 2.77e-01)
