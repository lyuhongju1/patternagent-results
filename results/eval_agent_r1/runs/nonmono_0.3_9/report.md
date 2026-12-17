# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One pattern was confirmed: g1 depends on g3. The weaker hints, g2 by category and g3 by logn, did not pass the multiple-testing bar. No evidence was found for row-order structure or for a role of int.

## Confirmed (1)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

g1 and g3 are linked. When rows are ordered by g3, neighbouring g1 values resemble each other more than they do after g3 is shuffled. This held on the held-out data. The test shows a dependence but not its form, which could be a trend or a change in spread.

- origin: survey
- exploration: 31.6 bits saved, p = 2.67e-07
- held-out: 23.6 bits saved, z = 5.88, p = 3.99e-09 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
