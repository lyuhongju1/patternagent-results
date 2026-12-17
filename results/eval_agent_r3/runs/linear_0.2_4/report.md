# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a link between g3 and g1, seen when rows are sorted by g3. It did not hold on the held-out part, so it is most likely chance. The other tests also found no reliable structure: not in row order, not in the links involving the category, the integer or the skewed column, and not in clusters. The data is consistent with independent columns, within what these tests can detect.

## Confirmed (0)

## Failed confirmation (2)

- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.78e-01)
- F27: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1']) (held-out p = 4.00e-01)
