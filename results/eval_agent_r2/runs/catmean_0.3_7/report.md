# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g3 and cat looked linked, with strong results when sorting by g3 and keeping cat. On the held-out part these results were weaker or absent. One variant (permuting cat) pointed the same way on held-out data, but it did not meet the confirmation threshold. The result that sorted by cat and tested g3 did not replicate at all. So a g3–cat link is a possible lead, not an established pattern. The other columns (g1, g2, logn, int) and the row order showed no structure. Any g3–cat link needs fresh data to settle.

## Confirmed (0)

## Failed confirmation (4)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
- S11: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 2.27e-02)
- F27: select(cols=['g3', 'cat']) > sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F28: sort_by(by=['g3'],keep=['cat']) | permute_column(col=cat) (held-out p = 3.67e-03)
