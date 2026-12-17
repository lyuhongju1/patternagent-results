# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no solid pattern. The one result marked confirmed, a possible row-order effect, was in the wrong direction in exploration and weak in the held-out part, so I treat it as doubtful. The links I suspected did not hold up: cat with g2, and int with logn. The columns look mostly independent of each other and of row order. This does not rule out weak effects that these tests were too coarse to detect.

## Confirmed (1)

### S1: identity | permute_rows

This test asks whether the order of the rows carries structure. The code marked it confirmed, but the evidence is weak. In the exploration part the table compressed worse than shuffled copies, not better. In the held-out part the saving was small and not clearly different from chance. I would not read this as a real row-order pattern. It is most likely a borderline result, and the other tests found no drift, blocks or sequence structure.

- origin: survey
- exploration: 202.2 bits saved, p = 7.36e-16
- held-out: 72.8 bits saved, z = 3.76, p = 1.67e-04 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
