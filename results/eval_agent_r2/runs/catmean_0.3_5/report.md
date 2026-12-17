# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No findings were confirmed. Three survey results looked promising on the exploration part: a link between cat and the other columns, a link between cat and g3, and a link between g3 and the other columns. None held up on the held-out part. Follow-up tests found no other links. Row order showed no structure. The data is consistent with no detectable structure beyond the individual column distributions.

## Confirmed (0)

## Failed confirmation (3)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.54e-01)
- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.00e+00)
- S15: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 9.54e-01)
