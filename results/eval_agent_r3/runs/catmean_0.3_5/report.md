# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The exploration part suggested a link between the category column and g3, but none of the candidates held up on the held-out part. This looks like chance or a weak effect that the data cannot distinguish from noise. The row order showed no structure, and the other columns showed no reliable links.

## Confirmed (0)

## Failed confirmation (5)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.54e-01)
- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.00e+00)
- S15: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 9.54e-01)
- F28: sort_by(by=['cat'],keep=['g3', 'logn']) | permute_column(col=cat) (held-out p = 1.00e+00)
- F29: sort_by(by=['cat'],keep=['g2', 'g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
