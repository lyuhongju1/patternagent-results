# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows at most one weak link, between g3 and g1. The targeted tests found no dependence of g2 on the other columns, no link between cat and int, no row-order structure and no clustering. Apart from that weak link, the columns look largely independent. The test count was kept low, but a small effect could still have been missed.

## Confirmed (1)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, the neighbouring g1 values compress slightly better than they do when g3 is shuffled. This suggests a weak link between g3 and g1. The effect is small, and I would treat it cautiously.

- origin: survey
- exploration: 31.6 bits saved, p = 2.67e-07
- held-out: 23.6 bits saved, z = 5.88, p = 3.99e-09 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
