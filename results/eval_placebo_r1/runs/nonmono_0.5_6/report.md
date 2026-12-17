# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data is mostly consistent with independent columns and no row-order structure. Two results were labelled confirmed, but both are weak: a possible g1–g3 link that did not reproduce in the held-out part, and a tentative two-group clustering. Targeted follow-ups on g2–g3 and on cat's effect on the Gaussian columns found nothing. I cannot claim any strong pattern.

## Confirmed (2)

### S22: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting rows by g1 and looking at g3 was flagged as a possible link between g1 and g3. The held-out part did not show the same compression gain, so I would treat this as weak and probably not a real effect despite the confirmed label.

- origin: survey
- exploration: 65.4 bits saved, p = 4.08e-33
- held-out: 40.0 bits saved, z = 3.08, p = 2.06e-03 (threshold 3.33e-03)

### S24: cluster(k=2,keep=['int', 'g2', 'g1'],on=['logn', 'cat', 'g3']) | permute_columns(cols=['logn', 'cat', 'g3'])

Grouping rows into two clusters based on logn, cat and g3, then looking at int, g2 and g1, gave a small compression gain over shuffles. The gain in the held-out part was in the same direction but modest, so the evidence for two loosely separated groups is tentative.

- origin: survey
- exploration: 51.6 bits saved, p = 3.72e-08
- held-out: 44.1 bits saved, z = 3.94, p = 8.25e-05 (threshold 3.33e-03)

## Failed confirmation (1)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
