# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. In the exploration part, g3 and cat appeared linked, but none of the candidate results held on the held-out part. The closest was the g3-to-cat test, which saved some bits there but did not pass the threshold. The other tests showed no sign of an effect. So the data shows no reliable pattern. The g3-cat link is a lead that would need new data, not a finding. I found no evidence for row-order structure or for links involving g1, g2, logn or int.

## Confirmed (0)

## Failed confirmation (4)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
- S11: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 2.27e-02)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
- F28: sort_by(by=['g3'],keep=['cat', 'int']) | permute_columns(cols=['cat', 'int']) (held-out p = 7.69e-01)
