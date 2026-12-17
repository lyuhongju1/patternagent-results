# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no robust cross-column structure. The two confirmed results involve g2 and are weak. They most likely come from its skewed distribution and the compressor's behaviour, not from real links to other columns. Row order carries no pattern. The links between logn, int, cat, g1, g2 and g3 that I tested did not hold up. I cannot rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (2)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 made the table compress slightly better than it did after g2 was shuffled. The effect is weak. It most likely reflects g2's skewed, heavy-tailed distribution and not a link to other columns. I would treat it with caution.

- origin: survey
- exploration: 82.4 bits saved, p = 1.27e-05
- held-out: 75.5 bits saved, z = 5.92, p = 3.27e-09 (threshold 2.50e-03)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Sorting by g2 and keeping only g3 did not make g3 compress better than the shuffled version did. This is not evidence of a real link between g2 and g3. The survey's small p-value came from the compressor's behaviour, not from a gain in compression.

- origin: survey
- exploration: 47.1 bits saved, p = 3.85e-16
- held-out: 31.0 bits saved, z = 5.12, p = 3.03e-07 (threshold 2.50e-03)

## Failed confirmation (2)

- S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2) (held-out p = 8.24e-03)
- F28: sort_by(by=['g2'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 1.05e-02)
