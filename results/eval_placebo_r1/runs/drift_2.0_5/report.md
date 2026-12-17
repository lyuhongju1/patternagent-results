# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no clear structure. The one result marked confirmed, row-order structure, is weak. Its exploration result went the wrong way and its held-out support was not convincing. The targeted checks of g2 against g1 and of logn against cat found nothing. The columns look mostly independent. A weak row-order effect cannot be ruled out, and subtle dependencies the tests were not powered to detect may exist.

## Confirmed (1)

### S1: identity | permute_rows

This tests whether the order of the rows carries structure, such as drift or blocks, that shuffling whole rows would destroy. It was marked confirmed, but the evidence is weak. In the exploration part the row order compressed slightly worse than shuffled copies, not better. In the held-out part the saving was small and not clearly different from chance. I would treat this as no reliable row-order pattern, not as a real finding.

- origin: survey
- exploration: 273.3 bits saved, p = 1.97e-33
- held-out: 173.8 bits saved, z = 8.92, p = 4.61e-19 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
