# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g2 is determined jointly by g1 and g3. Neither column alone shows the link in the tests run, so it is likely an interaction or nonlinear relationship. No reliable structure was found involving int, cat, logn or row order. The tests did not establish the exact functional form of the g2 relationship.

## Confirmed (2)

### F27: cluster(k=4,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

Grouping rows by where they sit in the joint g1-g3 plane (four groups) makes g2 much more compressible than when g1 and g3 are shuffled together against g2. g2 depends on the combination of g1 and g3. This held on the held-out part.

- origin: focused
- exploration: 544.3 bits saved, p < 1e-300
- held-out: 156.9 bits saved, z = 32.18, p = 3.41e-227 (threshold 5.00e-03)

### F32: cluster(k=6,keep=['g2'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

The same joint g1-g3 dependence of g2 appears with a finer grouping (six groups), so it does not depend on the number of groups. It also held on the held-out part.

- origin: focused
- exploration: 296.7 bits saved, p < 1e-300
- held-out: 60.6 bits saved, z = 12.64, p = 1.21e-36 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
