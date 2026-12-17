# Pattern report (table)

Tests run on the exploration part: 35 (26 survey, 9 focused). Candidate threshold p < 2.86e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a joint dependence among g1, g2 and g3. Neither g1 nor g2 alone gave a monotone ordering link with g3, so the relation looks nonlinear or interaction-like. logn, int, cat and row order showed no confirmed structure. I did not identify the exact functional form.

## Confirmed (4)

### F27: cluster(k=4,keep=['logn', 'g3', 'int', 'cat'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Grouping rows by similarity in g1 and g2 leaves the remaining columns more compressible than when g1 and g2 are shuffled relative to them. Tests on the pieces showed that g3 carries this link. It did not show up for logn, int or cat.

- origin: focused
- exploration: 370.4 bits saved, p = 4.73e-136
- held-out: 164.5 bits saved, z = 12.61, p = 1.90e-36 (threshold 2.50e-03)

### F29: cluster(k=4,keep=['g3'],on=['g1', 'g2', 'cat']) | permute_columns(cols=['g1', 'g2', 'cat'])

Grouping rows by g1, g2 and cat together gives groups in which g3 is more predictable. The link is weaker than when cat is left out, so cat probably adds nothing and mostly dilutes it.

- origin: focused
- exploration: 45.0 bits saved, p = 2.27e-11
- held-out: 23.4 bits saved, z = 4.10, p = 4.21e-05 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g3'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

g3 depends on the joint position of g1 and g2. Rows that sit close together in the g1/g2 plane have similar g3 values. This is the cleanest statement of the main finding.

- origin: focused
- exploration: 289.4 bits saved, p < 1e-300
- held-out: 101.9 bits saved, z = 20.78, p = 6.33e-96 (threshold 2.50e-03)

### F33: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

The link also works in the other direction. Grouping rows by g1 and g3 makes g2 more predictable. Together with the g3 result, this points to a three-way dependence among g1, g2 and g3.

- origin: focused
- exploration: 184.8 bits saved, p = 3.70e-223
- held-out: 25.7 bits saved, z = 4.67, p = 3.03e-06 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
