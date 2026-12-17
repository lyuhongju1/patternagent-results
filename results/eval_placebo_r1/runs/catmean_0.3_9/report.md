# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows little reliable structure. One weak candidate, a link between g3 and the other columns, was marked confirmed. Its held-out evidence was weak. The other candidates did not hold on the held-out part. The follow-up tests of category versus logn and g3 versus g1 found nothing. The columns look mostly independent, and the rows show no order structure.

## Confirmed (1)

### S5: sort_by(by=['g3']) | permute_column(col=g3)

Sorting the rows by g3 made the table compress slightly better than it did for shuffled copies of g3. This is a weak signal that g3 values are related to the other columns. The held-out result was not convincing on its own, so treat this finding with caution.

- origin: survey
- exploration: 129.9 bits saved, p = 6.44e-10
- held-out: 57.7 bits saved, z = 3.60, p = 3.14e-04 (threshold 3.33e-03)

## Failed confirmation (2)

- S17: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.08e-02)
- S24: cluster(k=2,keep=['int', 'cat', 'g1'],on=['g2', 'g3', 'logn']) | permute_columns(cols=['g2', 'g3', 'logn']) (held-out p = 9.02e-03)
