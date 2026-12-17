# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data is mostly consistent with independent columns. The only result code confirmed was a weak sign of structure along the row order, and it is tentative because its direction was inconsistent across the two parts of the data. The follow-up tests found no dependence of g3 on cat and none between logn and g2. I found no clear links between columns. I can't rule out small effects that these tests were too coarse to detect.

## Confirmed (1)

### S1: identity | permute_rows

The table in its original row order compressed slightly differently from copies with the rows shuffled, which would point to weak structure along the row order, such as neighbouring rows resembling each other. The effect is small. The exploration part showed it in the opposite direction, and the held-out part showed it only weakly. Treat it as tentative.

- origin: survey
- exploration: 303.2 bits saved, p = 5.16e-28
- held-out: 121.0 bits saved, z = 7.02, p = 2.17e-12 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
