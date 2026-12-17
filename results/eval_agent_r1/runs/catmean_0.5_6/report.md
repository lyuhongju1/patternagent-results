# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one robust pattern: category is linked to g3, whose values differ by category. That pattern held in the held-out data. g3 also has structure when sorted by itself. I found no evidence of row-order structure. g1, logn and int showed no links to other columns. A weak g2 to logn lead did not hold up on retest. The tests cannot say what form the category differences take, such as shifts in mean or in spread.

## Confirmed (4)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category makes the table compress better than when category labels are shuffled. Category is tied to the values in the other columns, and g3 is the main part of that tie.

- origin: survey
- exploration: 87.9 bits saved, p = 1.11e-09
- held-out: 63.4 bits saved, z = 4.86, p = 1.18e-06 (threshold 2.50e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 compresses better than the shuffled version of g3. The g3 column has structure that sorting exposes, and this structure holds beyond what shuffling g3 alone preserves. The tests did not show which other column it relates to.

- origin: survey
- exploration: 100.6 bits saved, p = 3.46e-08
- held-out: 112.0 bits saved, z = 6.84, p = 7.86e-12 (threshold 2.50e-03)

### S9: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The g3 values differ systematically by category. Grouping rows by category makes g3 much more compressible than it is with shuffled category labels. This is the strongest and clearest pattern in the data.

- origin: survey
- exploration: 108.5 bits saved, p = 3.02e-50
- held-out: 77.9 bits saved, z = 15.08, p = 2.05e-51 (threshold 2.50e-03)

### F27: sort_by(by=['cat'],keep=['g3', 'g2']) | permute_column(col=cat)

Grouping by category still helps when g2 is kept alongside g3. This is consistent with the g3 link. It does not show that g2 has a category link of its own.

- origin: focused
- exploration: 90.4 bits saved, p = 2.04e-41
- held-out: 28.7 bits saved, z = 5.17, p = 2.39e-07 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
