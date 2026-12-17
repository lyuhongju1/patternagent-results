# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. In the exploration part, g3 and g1 looked linked: sorting by g3 made g1 compress better than shuffled data did. On the held-out part the same effect pointed the same way but was too weak to pass the confirmation threshold. It stays a suggestive lead, not an established pattern. No other column pairs, no link from the categorical or integer columns to g1, and no row-order structure showed anything reliable.

## Confirmed (0)

## Failed confirmation (2)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 7.96e-02)
- F27: select(cols=['g3', 'g1']) > sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.62e-02)
