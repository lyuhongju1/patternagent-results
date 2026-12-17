# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The exploration part showed a link between g3 and cat, but it did not hold on the held-out part. One candidate pointed the same way there, but it fell short of the required threshold. The data therefore gives no reliable evidence of structure. The other columns and the row order showed nothing either. The g3–cat link may be a chance result or a weak effect that this sample size cannot settle.

## Confirmed (0)

## Failed confirmation (4)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 2.46e-01)
- S11: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 2.27e-02)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
- F28: sort_by(by=['g3'],keep=['cat', 'int']) | permute_column(col=g3) (held-out p = 4.62e-01)
