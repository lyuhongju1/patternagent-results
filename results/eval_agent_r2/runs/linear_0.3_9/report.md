# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed link, between g1 and g3. The reverse-direction version of this link (sorting by g3, keeping g1) did not hold on held-out data. The data showed no row-order structure and no joint dependence of g2 on g1 and g3. The other columns (logn, int, cat) showed no reliable links to the rest.

## Confirmed (1)

### F27: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

g1 and g3 are linked. When rows are ordered by g1, the g3 values compress better than they do after g3 is shuffled. This held on the held-out data. The test does not show the shape of the link.

- origin: focused
- exploration: 31.3 bits saved, p = 2.70e-06
- held-out: 23.6 bits saved, z = 4.22, p = 2.46e-05 (threshold 5.00e-03)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.31e-01)
