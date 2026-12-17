# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. One candidate came out of exploration: the g3 column seemed to depend on row order. On the held-out part it saved some bits in the same direction but did not reach the required level, so I can't call it a real pattern. It may be weak order structure in g3, such as slow drift, but this data doesn't establish that. The other columns showed no order structure. I found no reliable links between columns or with the category and integer columns.

## Confirmed (0)

## Failed confirmation (1)

- F30: select(cols=['g3']) | permute_rows (held-out p = 1.41e-02)
