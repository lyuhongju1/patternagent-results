# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks mostly like independent columns with exchangeable rows. The only faint hint is that g3 may vary slightly by cat group, and that hint is weak and appears in two overlapping tests. The sort-by-g3 result did not hold on held-out data despite being flagged. I found no reliable link between logn and g1, no row-order structure, and no cluster structure that held up.

## Confirmed (3)

### S6: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged as compressing better than shuffled copies, but on the held-out part it did not save bits. The flag looks unreliable and I would not treat it as a real pattern.

- origin: survey
- exploration: 304.8 bits saved, p = 5.00e-33
- held-out: 103.4 bits saved, z = 5.19, p = 2.08e-07 (threshold 1.67e-03)

### S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Grouping rows by cat and looking at g3 saved a small number of bits on the held-out part. This hints that g3 may differ a little between cat groups. The effect is weak and the held-out evidence is marginal.

- origin: survey
- exploration: 197.3 bits saved, p < 1e-300
- held-out: 39.2 bits saved, z = 7.14, p = 9.33e-13 (threshold 1.67e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

This is the same cat-to-g3 check run again in the focused search. It showed a small gain on held-out data, but the held-out result is weak. It is at most a faint hint that g3 varies by cat group.

- origin: focused
- exploration: 197.3 bits saved, p < 1e-300
- held-out: 39.2 bits saved, z = 7.14, p = 9.33e-13 (threshold 1.67e-03)

## Failed confirmation (3)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 9.27e-03)
- S25: cluster(k=4,keep=['int', 'cat', 'g1'],on=['g2', 'logn', 'g3']) | permute_columns(cols=['g2', 'logn', 'g3']) (held-out p = 3.38e-01)
- S26: cluster(k=4,keep=['g2', 'logn', 'g3'],on=['int', 'cat', 'g1']) | permute_columns(cols=['int', 'cat', 'g1']) (held-out p = 6.46e-01)
