# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks mostly like independent columns: g1 and g3 roughly Gaussian, g2 wider, logn skewed, and int and cat small discrete variables. It has no row-order structure. The two findings that were marked confirmed are weak. Their held-out results were not convincing, so I would not treat either as a real pattern. Targeted tests for links between g1 and the other numeric columns, and between the numeric columns and cat or int, found nothing. I can't rule out small effects that these tests were too coarse to detect.

## Confirmed (2)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the table by g3 compressed it a little better than sorting after shuffling g3. This is the weak pattern that passed confirmation. The held-out check was not convincing, so it is probably a quirk of g3's distribution and not a real relationship with the other columns.

- origin: survey
- exploration: 130.4 bits saved, p = 2.16e-18
- held-out: 103.4 bits saved, z = 6.84, p = 7.86e-12 (threshold 3.33e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

Sorting by g3 and keeping only cat was flagged in exploration. On held-out data the compression gain did not appear, and it went the wrong way. It should be treated as doubtful, with no reliable link between g3 and cat.

- origin: survey
- exploration: 142.3 bits saved, p = 4.54e-281
- held-out: 52.1 bits saved, z = 15.75, p = 7.13e-56 (threshold 3.33e-03)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g2', 'logn', 'cat'],on=['g1', 'g3', 'int']) | permute_columns(cols=['g1', 'g3', 'int']) (held-out p = 6.15e-02)
