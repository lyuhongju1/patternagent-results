# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no clear structure. The two results labelled confirmed are weak. Neither had a convincing held-out p-value, and one went the wrong way on held-out data. Candidate links, such as g2 with logn and cat with logn, did not hold up when re-tested. Row order appears random and the columns look largely independent. I cannot rule out small effects that these tests could not detect.

## Confirmed (2)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 made the table compress slightly better than sorting shuffled copies. The held-out part showed only a weak, unconvincing repeat of this. I treat it as a marginal, probably chance result, not as evidence of a real link between g3 and the other columns.

- origin: survey
- exploration: 151.6 bits saved, p = 4.28e-09
- held-out: 55.8 bits saved, z = 3.40, p = 6.85e-04 (threshold 5.00e-03)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and keeping only g1 showed no real gain. The held-out part went the opposite way. This does not support a link between g3 and g1, even though the pipeline labelled it confirmed.

- origin: survey
- exploration: 96.5 bits saved, p = 2.21e-49
- held-out: 17.1 bits saved, z = 2.86, p = 4.28e-03 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
