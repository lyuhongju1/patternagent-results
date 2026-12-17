# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed pattern: a dependence between g3 and g1, which held on the held-out part. A suggested link between cat and g2 was seen in exploration but was not confirmed, so it is not established. Other columns, including logn and int, and row-order structure showed no reliable pattern. The tests cannot say what form the g1–g3 relation takes.

## Confirmed (1)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

The columns g3 and g1 are linked. When rows are ordered by g3, the g1 values form a smoother, more predictable sequence than they do when g3 is shuffled. This held on the exploration part and again on the held-out part. The test shows that a dependence exists. It does not say whether the relation is a simple correlation or a nonlinear shape.

- origin: survey
- exploration: 31.6 bits saved, p = 2.67e-07
- held-out: 23.6 bits saved, z = 5.88, p = 3.99e-09 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
