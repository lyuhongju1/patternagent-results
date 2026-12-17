# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The apparent link between g1 and g3 looked strong in the exploration part, in both sort directions. It did not hold on the held-out part, so it is most likely a chance result and should not be treated as real. The other tests found no reliable links involving g2, logn, int, cat or row order. This data is consistent with mostly unstructured columns. These tests cannot rule out a weak effect.

## Confirmed (0)

## Failed confirmation (2)

- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.86e-01)
