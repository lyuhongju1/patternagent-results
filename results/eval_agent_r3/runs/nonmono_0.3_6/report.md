# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: g3 is linked to the other columns in the table. The narrower claim that g3 specifically predicts g1 was not confirmed on held-out data, so which column carries the link is unresolved. No other structure was found. Row order, int, cat, logn and g2 showed nothing reliable.

## Confirmed (1)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

When rows are ordered by g3, the table as a whole compresses better than when g3 is shuffled against the other columns. So g3 is linked to at least one other column. The held-out data showed the same effect. The tests do not say which column it is. The narrower g3–g1 version did not hold up on the held-out data.

- origin: survey
- exploration: 99.6 bits saved, p = 7.51e-06
- held-out: 42.2 bits saved, z = 3.38, p = 7.16e-04 (threshold 3.33e-03)

## Failed confirmation (2)

- S15: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.29e-01)
- F28: sort_by(bins=8,by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 9.23e-02)
