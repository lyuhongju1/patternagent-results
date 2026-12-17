# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Summary: Only one weak finding was confirmed. It is a faint link between a clustering of g3, cat and g2 and the columns g1, logn and int. Apart from that, the data looks mostly like independent columns. I found no clear row-order structure. My follow-up tests on logn with g2 and on cat with int found nothing. The survey p-values were inconsistent with their z-scores, so I gave them little weight. The confirmed finding should be read cautiously.

## Confirmed (1)

### S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g3', 'cat', 'g2']) | permute_columns(cols=['g3', 'cat', 'g2'])

Rows grouped into four clusters based on g3, cat and g2 had somewhat more compressible g1, logn and int columns than shuffled data did. This hints that those three columns weakly depend on the group that g3, cat and g2 define. The effect is small. The held-out part showed only a modest saving, so treat it as tentative. I could not tie it to a specific mechanism.

- origin: survey
- exploration: 131.9 bits saved, p = 5.43e-14
- held-out: 32.3 bits saved, z = 3.01, p = 2.57e-03 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
