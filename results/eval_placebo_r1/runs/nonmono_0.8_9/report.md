# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data looks close to unstructured. The columns look largely independent of each other, and row order carries no clear pattern. The one result marked confirmed, a possible link between g1 and g3, is weak and conflicts with its own exploration-phase result. It needs replication before anyone relies on it. Two other candidates did not hold up on held-out data. The targeted follow-up tests on logn found nothing.

## Confirmed (1)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting rows by g1 and looking at g3 was flagged as a possible link between g1 and g3. The evidence is weak. In the exploration part the compression gain was negative, and in the held-out part it was small. Treat this as a tentative lead, not an established relationship.

- origin: survey
- exploration: 209.7 bits saved, p = 1.29e-216
- held-out: 31.2 bits saved, z = 5.32, p = 1.06e-07 (threshold 3.33e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.85e-01)
- S4: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
