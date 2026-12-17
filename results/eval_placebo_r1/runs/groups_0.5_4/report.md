# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. One survey candidate, a possible link between g1 and g3, did not hold on the held-out data. The follow-up tests on cat with g3, and on int with g2 and with logn, were not significant. I found no evidence of row-order structure or of dependence between columns. The data looks like independent columns with exchangeable rows. This does not rule out weak effects that the limited number of tests could not detect.

## Confirmed (0)

## Failed confirmation (1)

- S15: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
