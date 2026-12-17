# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One finding was confirmed: category is linked to g3 and its mix shifts along g3. The earlier survey signals involving cat alone and g3 alone did not hold on held-out data. I found no reliable evidence of row-order structure or of links involving the other columns. Only a small number of follow-up tests were run, so weaker effects may have gone undetected.

## Confirmed (1)

### F27: sort_by(bins=8,by=['g3'],keep=['cat']) | permute_column(col=cat)

The category label is linked to g3. When rows are ordered by g3, the category labels fall into runs and are not mixed at random. Some categories are more common at low g3 values and others at high g3 values. The link held on the held-out data.

- origin: focused
- exploration: 52.1 bits saved, p = 7.54e-28
- held-out: 12.6 bits saved, z = 3.33, p = 8.61e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.54e-01)
- S6: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.00e+00)
- S15: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 9.54e-01)
