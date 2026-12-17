# Pattern report (table)

Tests run on the exploration part: 34 (26 survey, 8 focused). Candidate threshold p < 2.94e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one real pattern: g2 depends jointly on g1 and g3. The dependence appears only when the two are considered together, which suggests an interaction effect on g2's level or spread. It held up on the held-out part. The data does not show a link of g2 with cat, int or logn. It shows no dependence on row order. It shows no simple one-column relation between g1 or g3 and g2. The exact form of the g1-g3 interaction was not pinned down.

## Confirmed (4)

### S26: cluster(k=4,keep=['int', 'g2', 'logn'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Rows grouped by similarity in g1, cat and g3 have more predictable int, g2 and logn values than shuffled data. Follow-up tests show that g2 accounts for this. int and logn contribute nothing on their own.

- origin: survey
- exploration: 91.6 bits saved, p = 2.28e-09
- held-out: 42.9 bits saved, z = 3.47, p = 5.17e-04 (threshold 2.50e-03)

### F27: cluster(k=4,keep=['g2'],on=['g1', 'cat', 'g3']) | permute_columns(cols=['g1', 'cat', 'g3'])

Grouping rows by g1, cat and g3 makes g2 more compressible than in shuffles. This confirms that g2 is tied to the other three columns. cat is not needed for the effect.

- origin: focused
- exploration: 90.7 bits saved, p = 4.21e-46
- held-out: 25.0 bits saved, z = 4.44, p = 8.84e-06 (threshold 2.50e-03)

### F30: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Grouping rows into a few clusters by g1 and g3 together makes g2 much more compressible. This was the strongest and cleanest result. Neither g1 nor g3 alone showed this link in exploration, so g2 seems to depend on the combination of the two, for example on where a row lies in the g1-g3 plane.

- origin: focused
- exploration: 425.3 bits saved, p < 1e-300
- held-out: 131.3 bits saved, z = 23.32, p = 2.62e-120 (threshold 2.50e-03)

### F34: cluster(k=8,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

A finer split of the g1-g3 plane into more clusters also shows g2 is predictable from the joint position in g1 and g3. This agrees with the coarser clustering result and does not add a separate effect.

- origin: focused
- exploration: 146.1 bits saved, p = 3.04e-105
- held-out: 18.5 bits saved, z = 3.61, p = 3.05e-04 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
