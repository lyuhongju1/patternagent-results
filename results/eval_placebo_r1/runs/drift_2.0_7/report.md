# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no strong or reliable structure. The only item marked confirmed is a row-order test. Its exploration result went the wrong way, and its held-out result was not significant on its own, so I read it as a weak or spurious flag. Links between columns, such as int or cat with g2 or logn, did not hold up in follow-up tests. The columns look mostly independent and the row order looks unstructured. The tests could not rule out small effects.

## Confirmed (1)

### S1: identity | permute_rows

This test asks whether the current row order carries structure, such as drift or neighbouring rows resembling each other. The code marked it confirmed, but the evidence is weak. In the exploration part the row order compressed slightly worse than shuffled order. In the held-out part the saving was not significant. I would treat this as no reliable row-order structure, not as a real pattern.

- origin: survey
- exploration: 296.3 bits saved, p = 2.35e-32
- held-out: 160.5 bits saved, z = 5.44, p = 5.36e-08 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
