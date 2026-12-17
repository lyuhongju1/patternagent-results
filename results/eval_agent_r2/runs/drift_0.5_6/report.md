# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was row-order structure in g3. It looked strong in exploration, but it did not hold on the held-out part, so it should not be treated as real. The other signals were weak and did not pass the corrected threshold. These were a hint of row-order structure in g2 and a possible link between g2 and g1. The data show no reliable evidence of dependence between columns or of structure along the row order. This does not prove that none exists. Only a limited set of tests was run, and weak effects could be missed.

## Confirmed (0)

## Failed confirmation (1)

- F28: select(cols=['g3']) | permute_rows (held-out p = 3.08e-01)
