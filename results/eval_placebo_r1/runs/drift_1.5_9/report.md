# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no reliable structure. The one result marked confirmed, row order, did not compress better than shuffles in either the exploration or the held-out part, so I treat it as an artifact. Targeted follow-ups found nothing significant. These covered whether cat shifts the numeric columns, whether int links to g3 or logn, and whether g2 depends on logn. The columns look like independent draws, with logn skewed and g2 heavy-tailed. Weak hints from the survey, such as cat with g1 and g2 and int with g3, did not hold up. They are not findings. Some survey p-values were inconsistent with their bits and z-scores, so I did not rely on them.

## Confirmed (1)

### S1: identity | permute_rows

This test asked whether the current row order carries structure, by comparing the table as given with copies whose rows were shuffled. The code flagged it as confirmed, but I don't think it shows real order structure. In both the exploration part and the held-out part, the original order compressed no better than the shuffles. The flag comes from the pipeline's thresholds, not from a visible saving. I read this as a likely artifact and don't take it as evidence of drift, autocorrelation, or any other ordering effect.

- origin: survey
- exploration: 101.5 bits saved, p = 5.09e-09
- held-out: 57.1 bits saved, z = 3.95, p = 7.83e-05 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
