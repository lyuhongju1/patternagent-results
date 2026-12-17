# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no reliable structure. The one result marked confirmed, on row order, did not actually compress better than its shuffles, so I do not trust it as a pattern. The follow-up tests of g2 against logn, g2 against g1 and g3 against cat found nothing significant. The columns look roughly independent and without row-order structure. I cannot rule out weak effects that these few tests were too weak to detect.

## Confirmed (1)

### S1: identity | permute_rows

This test asked whether the order of the rows carries structure. It was marked confirmed, but I don't think it shows a real pattern. In both the exploration and held-out parts, the data compressed no better than shuffled copies, and the bits saved were negative. I read this as no evidence of row-order structure, and treat the confirmed label with caution.

- origin: survey
- exploration: 184.8 bits saved, p = 1.81e-09
- held-out: 114.5 bits saved, z = 7.38, p = 1.62e-13 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
