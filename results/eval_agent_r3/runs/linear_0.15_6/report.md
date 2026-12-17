# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g1 and g3 passed the exploration threshold but did not hold on the held-out part. The held-out results were weak, so this is not evidence of a real effect. The other columns (g2, logn, int, cat) and the row order showed nothing detectable. The data is consistent with mostly independent columns and random row order. A weak g1–g3 dependence cannot be ruled out, but it would need more data to settle.

## Confirmed (0)

## Failed confirmation (2)

- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.46e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.41e-02)
