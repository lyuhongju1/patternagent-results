# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

I found no convincing structure. The columns look largely independent, and row order carries no information. The flagged results mostly had tiny savings or savings in the wrong direction, and their held-out results were not significant. Some came from survey p-values that did not match the bits saved. I treat all of them as probably noise. The data does not show a reliable link between cat and g2, or between int and g1. Real but weak dependencies can't be ruled out with this sample.

## Confirmed (5)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 was flagged, but the held-out part gave no real support. I read this as a weak or spurious result, not a dependable pattern.

- origin: survey
- exploration: 182.7 bits saved, p = 4.27e-17
- held-out: 100.2 bits saved, z = 3.30, p = 9.78e-04 (threshold 1.67e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 was flagged, but on held-out data the table compressed worse than the shuffles. This is not evidence of structure.

- origin: survey
- exploration: 140.5 bits saved, p = 2.36e-10
- held-out: 99.7 bits saved, z = 3.47, p = 5.20e-04 (threshold 1.67e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

The link between g3 and g1, tested by sorting on g3, went in opposite directions in the two parts of the data. The held-out result was only marginal, so I treat it as doubtful.

- origin: survey
- exploration: 76.6 bits saved, p = 1.72e-33
- held-out: 28.7 bits saved, z = 4.80, p = 1.56e-06 (threshold 1.67e-03)

### S22: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

The link between g1 and g2, tested by sorting on g1, saved no bits on held-out data. The small p-value came with a negative saving, so I don't read it as a real pattern.

- origin: survey
- exploration: 55.3 bits saved, p = 2.45e-17
- held-out: 29.5 bits saved, z = 5.26, p = 1.46e-07 (threshold 1.67e-03)

### S23: cluster(k=2,keep=['logn', 'int', 'g2'],on=['g3', 'cat', 'g1']) | permute_columns(cols=['g3', 'cat', 'g1'])

Grouping rows into two clusters based on g3, cat and g1 gave a small saving in the other columns. It was not distinguishable from chance on held-out data, so it is weak at best.

- origin: survey
- exploration: 98.3 bits saved, p = 5.93e-08
- held-out: 59.1 bits saved, z = 4.08, p = 4.54e-05 (threshold 1.67e-03)

## Failed confirmation (1)

- S12: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 6.15e-01)
