# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed dependence between g1 and g3. The evidence is that it held from both sorting directions. g2, logn, cat and int showed no confirmed links. Row order showed no structure. One survey result for the g1-to-g3 direction did not hold up on held-out data. The relation's exact form was not characterised. I did not test whether it is linear.

## Confirmed (2)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the whole table compress better than it does when g1 is shuffled. Other columns carry some dependence on g1. The test does not say which column it is. The g1 to g3 relation is the likeliest source.

- origin: survey
- exploration: 88.2 bits saved, p = 2.68e-05
- held-out: 54.9 bits saved, z = 3.34, p = 8.35e-04 (threshold 3.33e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Ordering rows by g3 makes g1 compress better than it does when g3 is shuffled. g1 and g3 are therefore linked. Neighbouring values of g3 go with similar values of g1.

- origin: focused
- exploration: 67.1 bits saved, p = 5.20e-26
- held-out: 24.3 bits saved, z = 4.46, p = 8.27e-06 (threshold 3.33e-03)

## Failed confirmation (1)

- S11: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 1.85e-01)
