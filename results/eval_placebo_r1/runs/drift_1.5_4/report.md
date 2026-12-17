# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data looks close to independent noise. The columns showed no reliable links to each other. The follow-up tests on how cat and int relate to g2 and logn found nothing. The one confirmed result, a possible row-order effect, is weak and its direction was inconsistent between the two parts of the data, so it should be treated with caution. I cannot rule out small effects that these tests were too coarse to detect.

## Confirmed (1)

### S1: identity | permute_rows

The test asked whether the order of the rows carries structure beyond what shuffling whole rows would keep. It passed the confirmation step, but the evidence is weak. In the exploration part the table compressed slightly worse than its shuffles. On the held-out part it compressed somewhat better, but not convincingly. I would treat it as a possible hint of row-order structure at most, not an established pattern, and it needs replication.

- origin: survey
- exploration: 83.4 bits saved, p = 1.95e-07
- held-out: 49.2 bits saved, z = 2.95, p = 3.14e-03 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
