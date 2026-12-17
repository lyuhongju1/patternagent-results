# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

g3 depends on g1 and g2 together, as an interaction or a region-based relationship in the g1-g2 plane. Neither column shows it alone. cat adds little. In the tests run, logn, int and row order showed no confirmed structure. The exact functional form of the g1-g2-g3 link was not identified.

## Confirmed (3)

### F28: cluster(k=4,keep=['g3'],on=['g1', 'g2', 'cat']) | permute_columns(cols=['g1', 'g2', 'cat'])

Grouping rows by similarity in g1, g2 and cat puts rows with similar g3 values together. This holds on held-out data. Most of the effect comes from g1 and g2, with cat adding little.

- origin: focused
- exploration: 45.0 bits saved, p = 2.27e-11
- held-out: 23.4 bits saved, z = 4.10, p = 4.21e-05 (threshold 3.33e-03)

### F30: cluster(k=4,keep=['g3'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Grouping rows by their position in the g1-g2 plane gives groups with distinctly similar g3 values. This is the strongest finding, and it was confirmed on held-out data. g3 is linked to g1 and g2 jointly.

- origin: focused
- exploration: 289.4 bits saved, p < 1e-300
- held-out: 101.9 bits saved, z = 20.78, p = 6.33e-96 (threshold 3.33e-03)

### F33: sort_by(bins=4,by=['g1', 'g2'],keep=['g3']) | permute_column(col=g3)

Sorting rows into coarse g1 bands and then by g2 makes g3 more compressible. g3 changes with g2 within g1 bands, which is an interaction. Neither g1 nor g2 alone showed this in the survey. It was confirmed on held-out data.

- origin: focused
- exploration: 107.4 bits saved, p = 1.72e-64
- held-out: 81.2 bits saved, z = 6.12, p = 9.61e-10 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
