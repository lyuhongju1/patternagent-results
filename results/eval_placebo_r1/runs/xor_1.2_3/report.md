# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data shows little reliable structure. One clustering-based result was marked confirmed, but its effect is small and weak on the held-out data. Other leads, such as logn varying with cat and g3 being linked to g2, did not reproduce. There is no evidence of row-order structure. The data looks mostly like independent columns.

## Confirmed (1)

### S26: cluster(k=4,keep=['int', 'g2', 'logn'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Grouping rows by similarity in g1, cat and g3 made the other columns (int, g2, logn) compress slightly better than it did after those three columns were shuffled together. This is a weak hint that those three columns carry some information about the others. The effect was small and not clearly strong on the held-out part, so treat it as tentative.

- origin: survey
- exploration: 91.6 bits saved, p = 2.28e-09
- held-out: 42.9 bits saved, z = 3.47, p = 5.17e-04 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
