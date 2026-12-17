# Pattern report (table)

Tests run on the exploration part: 35 (26 survey, 9 focused). Candidate threshold p < 2.86e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 are linked jointly: each is predictable from the other two together, but not from any one alone. This suggests an interaction, such as a product, among them. The held-out data confirmed this. The earlier broader result that also used int did not hold up on held-out data, so it is not established. There was no confirmed evidence that cat, int or logn relate to the other columns, and no confirmed row-order structure. I did not pin down the exact functional form.

## Confirmed (2)

### F30: cluster(k=4,keep=['g1'],on=['g3', 'g2']) | permute_columns(cols=['g3', 'g2'])

Grouping rows by how g3 and g2 sit together sorts g1 into groups that compress much better than when g3 and g2 are shuffled relative to g1. g1 is tied to the joint behaviour of g3 and g2. Neither column shows this alone. The result held on the held-out data.

- origin: focused
- exploration: 680.5 bits saved, p < 1e-300
- held-out: 160.3 bits saved, z = 31.22, p = 5.14e-214 (threshold 2.50e-03)

### F35: cluster(k=4,keep=['g2'],on=['g1', 'g3']) | permute_columns(cols=['g1', 'g3'])

Grouping rows by how g1 and g3 sit together sorts g2 into groups that compress much better than under shuffling. g2 is tied to the joint behaviour of g1 and g3, which suggests an interaction among the three continuous columns. The result held on the held-out data.

- origin: focused
- exploration: 866.3 bits saved, p < 1e-300
- held-out: 319.2 bits saved, z = 55.07, p < 1e-300 (threshold 2.50e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g1', 'cat', 'logn'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 6.15e-02)
- F29: cluster(k=4,keep=['g1'],on=['g3', 'int', 'g2']) | permute_columns(cols=['g3', 'int', 'g2']) (held-out p = 5.12e-02)
