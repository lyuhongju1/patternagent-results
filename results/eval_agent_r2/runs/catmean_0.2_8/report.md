# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. One candidate link between g3 and cat stood out in the survey. On the held-out data it pointed the same way, but it was not strong enough to meet the confirmation bar. The two follow-up tests I ran did not support it either. The data therefore shows no reliable structure between columns or along row order. I cannot rule out a weak g3-cat relationship, but this analysis does not establish one. The heavy tail in one column and the skew in another are properties of single columns. They are not links between columns.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.50e-02)
