# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The only candidates were a link between g3 and g2, and both failed on the held-out part. They saved some bits there but not enough to count as significant. The g3-g2 link may be weak and real, or it may be chance. This data cannot settle which. The survey and focused tests showed nothing in cat, int or row order. Other candidates were weaker or were not run at all. The honest conclusion is that nothing here is established.

## Confirmed (0)

## Failed confirmation (2)

- S16: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.23e-01)
- F28: sort_by(bins=8,by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 6.84e-02)
