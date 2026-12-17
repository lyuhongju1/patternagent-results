# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data shows no reliable structure. The columns look largely independent and the rows look unordered. The five confirmed results come from the null models' calibration, not from clear patterns. In the exploration part, small p-values often came with zero or negative bit savings. In the held-out part, gains were absent, small or negative. Targeted follow-ups on links between g2 and logn or cat, and between g1 and int, found nothing. I would not treat any of these as real findings without further evidence.

## Confirmed (5)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category and comparing against a shuffled category column. The held-out part showed no compression gain, so this is not credible evidence of structure despite being marked confirmed.

- origin: survey
- exploration: 215.1 bits saved, p = 1.84e-25
- held-out: 70.2 bits saved, z = 3.11, p = 1.88e-03 (threshold 2.00e-03)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 and comparing against a shuffled g3 column. The held-out part gave only a small, weak gain. This is a tentative hint at most, and it may be an artifact of how the test was calibrated.

- origin: survey
- exploration: 202.4 bits saved, p = 9.13e-21
- held-out: 76.3 bits saved, z = 4.84, p = 1.32e-06 (threshold 2.00e-03)

### S8: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Sorting by category and keeping g3, against a shuffled category column. The gain in the exploration part was negative and the held-out gain was small. There is no clear link between category and g3.

- origin: survey
- exploration: 166.0 bits saved, p = 3.12e-240
- held-out: 46.1 bits saved, z = 7.34, p = 2.18e-13 (threshold 2.00e-03)

### S23: cluster(k=2,keep=['g3', 'int', 'g2'],on=['cat', 'logn', 'g1']) | permute_columns(cols=['cat', 'logn', 'g1'])

Grouping rows into two clusters based on cat, logn and g1, and keeping g3, int and g2, against shuffling those three clustering columns together. The held-out compression was slightly worse than for the shuffles, so there is no real gain. The small p-value reflects the test's behaviour, not a pattern in the data.

- origin: survey
- exploration: 179.9 bits saved, p = 2.18e-43
- held-out: 90.1 bits saved, z = 7.37, p = 1.69e-13 (threshold 2.00e-03)

### S24: cluster(k=2,keep=['cat', 'logn', 'g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2'])

Grouping rows into two clusters based on g3, int and g2, and keeping cat, logn and g1, against shuffling those clustering columns together. The held-out gain was modest and not clearly distinguishable from chance. It is weak evidence at best.

- origin: survey
- exploration: 140.2 bits saved, p = 4.13e-20
- held-out: 68.4 bits saved, z = 6.58, p = 4.65e-11 (threshold 2.00e-03)

## Failed confirmation (0)

(none)
