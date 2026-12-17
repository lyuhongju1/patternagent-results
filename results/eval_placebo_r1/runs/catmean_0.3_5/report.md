# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. Three candidates from the survey did not hold on the held-out data. The two follow-up tests I ran in the focused search also showed nothing. The data is consistent with independent columns and no row-order structure. This does not prove that no structure exists. Only a limited set of tests was run, and weak effects could be missed.

## Confirmed (0)

## Failed confirmation (3)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.54e-01)
- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.00e+00)
- S15: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 9.54e-01)
