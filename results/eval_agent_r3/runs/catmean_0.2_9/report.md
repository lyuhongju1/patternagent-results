# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The apparent link between g3 and cat in the exploration data did not hold in the held-out part, so it is most likely a chance result. I found no reliable evidence of structure in row order, between columns, or in clusters. This does not prove the data has no structure. It means the tests I ran found nothing that replicated.

## Confirmed (0)

## Failed confirmation (2)

- S12: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 5.25e-01)
- F28: sort_by(bins=8,by=['g3'],keep=['cat']) | permute_column(col=cat) (held-out p = 7.38e-01)
