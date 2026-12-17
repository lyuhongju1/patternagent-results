# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks mostly like independent columns. The only confirmed result is a weak, inconsistent hint about row order, and the direction of the effect differed between the two parts. The targeted follow-ups for a g3-logn link and an int-g1 link found nothing. No reliable links between columns were detected. This does not rule out weak or nonlinear structure that these tests could not see.

## Confirmed (1)

### S1: identity | permute_rows

The test asked whether the current row order carries structure, such as drift or blocks, that shuffling whole rows would destroy. It was marked confirmed, but the evidence is weak and inconsistent. In the exploration part the original order compressed worse than the shuffles. On the held-out part it compressed slightly better, with a p-value that is not small. I would treat this as at most a faint hint of row-order structure and not as an established pattern.

- origin: survey
- exploration: 290.0 bits saved, p = 3.86e-27
- held-out: 86.4 bits saved, z = 4.86, p = 1.20e-06 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
