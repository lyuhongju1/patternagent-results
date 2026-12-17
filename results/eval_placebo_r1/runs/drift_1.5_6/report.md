# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data show no reliable structure. The one confirmed item, about row order, is weak and contradicted by the exploration direction. The targeted checks of g1 and logn against g2 found no links. Columns look largely independent. I did not find any relationship between the categorical or integer columns and the continuous ones. Other subtle structure cannot be ruled out with this limited testing.

## Confirmed (1)

### S1: identity | permute_rows

This tests whether the order of the rows carries structure, by comparing the table as given against copies with whole rows shuffled. The result is weak and should be treated with caution. In the exploration part the table compressed slightly worse than the shuffles, which is the opposite of what a real ordering effect would give. The held-out part did not show a clear gain either. I see no convincing evidence that row order matters, and I would not treat this as an established pattern.

- origin: survey
- exploration: 170.8 bits saved, p = 7.51e-10
- held-out: 88.1 bits saved, z = 4.46, p = 8.02e-06 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
