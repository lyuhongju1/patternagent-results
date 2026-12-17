# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

One pattern was confirmed: g2 is tied to g3 and g1 jointly. The earlier g3-alone result did not hold on held-out data. The weaker hints involving logn did not reach confirmation. No evidence was found for row-order structure or for links involving cat or int. The form of the g2 relationship (linear versus interaction) was not determined.

## Confirmed (1)

### F27: sort_by(bins=4,by=['g3', 'g1'],keep=['g2']) | permute_column(col=g2)

The values of g2 are linked to g3 and g1 taken together. When rows are grouped by g3 (coarsely) and then ordered by g1, g2 becomes more compressible than when g2 is shuffled. This suggests g2 depends on a combination of g3 and g1, and the link held on the held-out data.

- origin: focused
- exploration: 30.4 bits saved, p = 5.17e-07
- held-out: 13.5 bits saved, z = 2.81, p = 4.98e-03 (threshold 5.00e-03)

## Failed confirmation (1)

- S16: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.23e-01)
