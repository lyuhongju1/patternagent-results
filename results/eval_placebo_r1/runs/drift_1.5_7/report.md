# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data look mostly like independent columns with no strong links between them. The only item marked confirmed is a faint hint of structure in row order, and its support is weak. The exploration part pointed the opposite way and the held-out gain was not convincing. The targeted checks found no dependence of g2 on cat and no link between logn and g3. Nothing here supports a firm claim of real structure.

## Confirmed (1)

### S1: identity | permute_rows

The table in its original row order compressed slightly differently from copies with the rows shuffled, which would suggest some structure in row order. The evidence is weak. In the exploration part the shuffles actually did better, and the held-out part showed only a small, unconvincing gain. I would treat this as a tentative signal at most, not an established pattern.

- origin: survey
- exploration: 118.3 bits saved, p = 1.42e-05
- held-out: 72.1 bits saved, z = 4.32, p = 1.57e-05 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
