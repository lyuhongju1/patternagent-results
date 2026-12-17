# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. In the exploration part, g3 and g1 looked linked, since sorting by g3 made g1 compress better than after shuffling g3. On the held-out part the effect did not reach significance, though it pointed the same way, so it stays a suggestive lead and not a finding. The data shows no confirmed link between g3 and cat, int or g2, and no confirmed row-order structure. The g3 and g1 link would need more data to settle.

## Confirmed (0)

## Failed confirmation (2)

- F30: sort_by(by=['g3'],keep=['cat', 'g1']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F31: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 8.15e-02)
