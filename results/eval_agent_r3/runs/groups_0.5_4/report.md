# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a link between g1 and g3, and it did not hold on the held-out data, so it may be chance or a weak effect. Other tested links and row-order structure showed nothing reliable. The data shows no confirmed pattern.

## Confirmed (0)

## Failed confirmation (2)

- S15: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
- F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
