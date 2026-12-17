# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was a link between g3 and g1, seen when rows were sorted by g3. It did not hold on the held-out data, so it is most likely chance. Nothing else in the survey stood out: row order, cat, int, logn and g2 showed no reliable structure. The data is consistent with mostly independent columns. This does not rule out weak effects that these tests were too small to detect.

## Confirmed (0)

## Failed confirmation (2)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.23e-01)
- F27: select(cols=['g3', 'g1']) > sort_by(by=['g3'],keep=['g1']) | permute_column(col=g1) (held-out p = 5.85e-01)
