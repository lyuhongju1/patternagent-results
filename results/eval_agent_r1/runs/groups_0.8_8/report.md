# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a robust dependence between g1 and g3, confirmed on held-out data from both directions. A link between g1 and g2 is suggestive but was not confirmed on its own. No link was found for cat, int or logn, and there was no clear row-order structure.

## Confirmed (4)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table more compressible than when g3 is shuffled. g3 is therefore tied to the other columns, most plausibly g1.

- origin: survey
- exploration: 209.4 bits saved, p = 6.98e-15
- held-out: 67.7 bits saved, z = 3.58, p = 3.46e-04 (threshold 1.67e-03)

### S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are sorted by g1, g3 becomes much more predictable. g1 and g3 move together, and the link holds on held-out data.

- origin: survey
- exploration: 105.0 bits saved, p = 9.06e-78
- held-out: 19.4 bits saved, z = 3.52, p = 4.26e-04 (threshold 1.67e-03)

### F27: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

The g1-g3 link also shows when sorting by g3 and looking at g1. It is a two-way dependence between the two columns, not an artefact of one direction.

- origin: focused
- exploration: 96.6 bits saved, p = 2.13e-76
- held-out: 18.5 bits saved, z = 3.97, p = 7.10e-05 (threshold 1.67e-03)

### F28: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1)

Sorting by g1 makes g3 and g2 together more compressible. This is consistent with the g1-g3 link, and g2 may add a weaker dependence on g1. This test alone does not show that g2 contributes.

- origin: focused
- exploration: 126.3 bits saved, p = 4.12e-70
- held-out: 17.7 bits saved, z = 4.30, p = 1.69e-05 (threshold 1.67e-03)

## Failed confirmation (2)

- S2: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 3.23e-03)
- S12: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 4.75e-02)
