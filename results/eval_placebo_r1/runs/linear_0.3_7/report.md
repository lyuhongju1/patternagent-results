# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks mostly like independent columns. One weak, tentative link involving g1 was flagged as confirmed, but its support is marginal. The targeted checks of logn against int, and of g2 and g3 against cat, found nothing. The other survey candidates failed on held-out data. I found no clear row-order structure and no strong dependence between columns.

## Confirmed (1)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 made the table compress somewhat better than it did for shuffled copies of g1. This hints at a weak link between g1 and the other columns. The evidence is marginal. The exploration result was negative in bits saved, and the held-out part showed only a modest, non-decisive gain. Treat it as tentative.

- origin: survey
- exploration: 143.1 bits saved, p = 1.24e-08
- held-out: 57.2 bits saved, z = 3.57, p = 3.56e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.70e-02)
- S17: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S26: cluster(k=4,keep=['g2', 'g3', 'logn'],on=['int', 'g1', 'cat']) | permute_columns(cols=['int', 'g1', 'cat']) (held-out p = 3.38e-01)
