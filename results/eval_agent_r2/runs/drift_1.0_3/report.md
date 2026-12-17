# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The exploration part pointed to row-order structure, mostly in one of the numeric columns, g3. On the held-out part that signal was weaker and did not meet the bar. It is a lead, not a finding. No links between columns showed up, and the other columns showed no row-order structure. The data is consistent with mostly unstructured columns, though a weak order effect in g3 may exist and would need more data to settle.

## Confirmed (0)

## Failed confirmation (2)

- S1: identity | permute_rows (held-out p = 6.15e-02)
- F29: select(cols=['g3']) | permute_rows (held-out p = 3.41e-02)
