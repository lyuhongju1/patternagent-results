# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One survey result looked promising: grouping rows by g1, g2 and category and then checking g3, int and logn. It did not hold on the held-out data, and my follow-up tests did not strengthen it. It was most likely a chance result. The survey and focused tests found no sign of structure in row order, no reliable link between single columns, and no category or integer group effects. Within what was tested, the data look like independent columns. Weaker structure could still be present, but nothing here supports claiming it.

## Confirmed (0)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['g3', 'int', 'logn'],on=['g2', 'g1', 'cat']) | permute_columns(cols=['g2', 'g1', 'cat']) (held-out p = 8.92e-01)
