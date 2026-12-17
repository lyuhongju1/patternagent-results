# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The only confirmed item is the row-order test, and its bits saved were negative in both the exploration and held-out parts, so it does not show real row-order structure. The follow-ups on logn against g1 and int, and on g2 against cat, found nothing significant. Overall the data looks like mostly independent columns in random row order. Weak dependencies between columns cannot be ruled out, but none were supported here.

## Confirmed (1)

### S1: identity | permute_rows

This test asked whether the current row order carries structure that shuffling the rows destroys. It passed the automatic confirmation rule, but the data compressed no better than the shuffled copies in the exploration or held-out part. The saving was negative in both. I read this as a lack of row-order structure, not as evidence for it, and I would not treat it as a real pattern.

- origin: survey
- exploration: 190.3 bits saved, p = 3.21e-11
- held-out: 81.9 bits saved, z = 4.34, p = 1.40e-05 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
