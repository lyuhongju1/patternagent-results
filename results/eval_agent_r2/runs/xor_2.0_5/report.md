# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed dependence among the three Gaussian-like columns g1, g2 and g3. g3 is tied to the joint position of g1 and g2, and g1 is tied to g2 and g3. The cluster-based tests find this clearly, so the relation is probably nonlinear or grouped rather than a simple link. The tests found no support that cat, int or logn relate to the other columns, and no support for structure along the row order. The exact form of the g1-g2-g3 relation was not pinned down.

## Confirmed (4)

### S26: cluster(k=4,keep=['logn', 'g3', 'int'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

Grouping rows by similarity in cat, g1 and g2 gives groups whose remaining columns (logn, g3, int) compress better than under shuffling. The follow-up tests show g3 carries this, not logn or int.

- origin: survey
- exploration: 346.8 bits saved, p = 3.89e-105
- held-out: 140.2 bits saved, z = 11.36, p = 6.92e-30 (threshold 2.50e-03)

### F28: cluster(k=4,keep=['g3'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

Groups formed from cat, g1 and g2 line up with g3 values: g3 behaves differently across these groups, which breaks if those columns are shuffled away from g3.

- origin: focused
- exploration: 224.2 bits saved, p = 2.87e-274
- held-out: 89.2 bits saved, z = 21.27, p = 2.31e-100 (threshold 2.50e-03)

### F31: cluster(k=4,keep=['g3'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Groups formed from g1 and g2 alone organise g3 strongly. This is the clearest form of the link: g3 depends on where a row sits in the g1-g2 plane, and cat is not needed.

- origin: focused
- exploration: 724.7 bits saved, p < 1e-300
- held-out: 224.3 bits saved, z = 46.87, p < 1e-300 (threshold 2.50e-03)

### F33: cluster(k=4,keep=['g1'],on=['g2', 'g3']) | permute_columns(cols=['g2', 'g3'])

Groups formed from g2 and g3 organise g1 strongly, which supports the same three-way dependence among g1, g2 and g3 seen from the other side.

- origin: focused
- exploration: 686.7 bits saved, p < 1e-300
- held-out: 207.0 bits saved, z = 34.24, p = 5.94e-257 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
