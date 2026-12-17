# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data is mostly unstructured. Columns look largely independent and there is no row-order structure. The only result marked confirmed is a weak link between g1 and g3. Its held-out support was marginal, so it needs replication. Links involving cat, int, logn and g2 were not supported.

## Confirmed (1)

### S16: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are sorted by g1, the g3 column compresses slightly better than it does when g1 is shuffled. This points to a weak link between g1 and g3. The effect is small, and the held-out part showed it only weakly, so treat it with caution.

- origin: survey
- exploration: 156.8 bits saved, p = 1.24e-121
- held-out: 61.0 bits saved, z = 4.14, p = 3.44e-05 (threshold 3.33e-03)

## Failed confirmation (2)

- S3: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 6.15e-02)
- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
