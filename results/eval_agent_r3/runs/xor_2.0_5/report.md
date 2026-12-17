# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's main structure is that g3 depends on the joint position of g1 and g2. The dependence is group-like or nonlinear, and it held on held-out data. We found no evidence that cat, int or logn are linked to g3 or to the others, and no evidence of row-order structure. The exact shape of the g1/g2/g3 relation was not worked out. We only showed that four groups capture it.

## Confirmed (3)

### S26: cluster(k=4,keep=['logn', 'g3', 'int'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

Rows grouped by similarity in cat, g1 and g2 into four clusters show systematic differences in logn, g3 and int. Later tests show that g3 accounts for this. The others add little.

- origin: survey
- exploration: 346.8 bits saved, p = 3.89e-105
- held-out: 140.2 bits saved, z = 11.36, p = 6.92e-30 (threshold 3.33e-03)

### F28: cluster(k=4,keep=['g3'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

g3 differs systematically between the four groups formed from cat, g1 and g2. Shuffling those columns against g3 destroys the effect, so g3 is tied to them.

- origin: focused
- exploration: 224.2 bits saved, p = 2.87e-274
- held-out: 89.2 bits saved, z = 21.27, p = 2.31e-100 (threshold 3.33e-03)

### F30: cluster(k=4,keep=['g3'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

g3 is strongly tied to where a row sits in the g1/g2 plane. Four groups built from g1 and g2 alone separate g3 values very clearly, which points to a nonlinear or group-wise relation. cat is not needed for the effect.

- origin: focused
- exploration: 724.7 bits saved, p < 1e-300
- held-out: 224.3 bits saved, z = 46.87, p < 1e-300 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
