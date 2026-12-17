# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data looks close to independent columns. One weak finding was confirmed: sorting by g3 gives a small compression gain. It is probably a simple effect of g3's own distribution and not a link to other columns. No convincing dependence was found between cat or int and the continuous columns, among g1, g2 and g3, or in row order. The follow-up tests found nothing. Weak effects below the detection threshold cannot be ruled out.

## Confirmed (1)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the rows by g3 made the table compress slightly better than it did after shuffling g3. This is a weak effect, and it is not clearly separate from g3's own distribution. The held-out part showed a similar direction of savings, but with weak evidence, so it should be read cautiously. It does not show that g3 is linked to any other column.

- origin: survey
- exploration: 99.6 bits saved, p = 7.51e-06
- held-out: 42.2 bits saved, z = 3.38, p = 7.16e-04 (threshold 5.00e-03)

## Failed confirmation (1)

- S15: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.29e-01)
