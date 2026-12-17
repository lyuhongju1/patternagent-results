# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The two candidates were a link between the category column and the other columns, and a link between the category column and g3. Both looked strong in exploration, but neither held on the held-out data, so they are probably chance. The follow-up tests found no dependence of g2, logn or g1 on the category column. Shuffling row order showed no structure along the rows. With this data I can't claim any real structure.

## Confirmed (0)

## Failed confirmation (2)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 5.54e-01)
- S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
