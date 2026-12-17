# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no clear structure. The columns look largely independent, and row order carries no signal. The one result marked confirmed did not hold up on the held-out part, which showed no compression gain and a non-significant p-value, so I read it as a probable false positive. The targeted follow-ups for g2 against int and g1, and g3 against cat, were also null. Small dependencies cannot be ruled out, because only a few tests were run on a modest number of rows.

## Confirmed (1)

### S26: cluster(k=4,keep=['g1', 'int', 'cat'],on=['logn', 'g3', 'g2']) | permute_columns(cols=['logn', 'g3', 'g2'])

Grouping rows by similarity in logn, g3 and g2 and then checking g1, int and cat did not give a reliable pattern. The held-out part saved no bits against the shuffles, so the confirmed label looks inconsistent with the held-out numbers. I would treat this as a likely false positive and not as real structure.

- origin: survey
- exploration: 85.4 bits saved, p = 1.81e-07
- held-out: 37.6 bits saved, z = 2.99, p = 2.78e-03 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
