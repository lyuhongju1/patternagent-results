# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Summary: The data look mostly like independent columns. One cluster-based result, linking category, g1 and g2 to logn, g3 and int, was marked confirmed by the pipeline, but the evidence is weak and I would treat it cautiously. A suspected g2 and g3 dependence was not supported by the follow-up tests. I found no evidence of row-order structure. Links between category and the numeric columns were also not supported.

## Confirmed (1)

### S26: cluster(k=4,keep=['logn', 'g3', 'int'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

Grouping rows into four clusters based on category, g1 and g2 lets the remaining columns (logn, g3, int) compress slightly better than when those three columns are shuffled against the clustering columns. The effect is small. In the held-out part the saving was in the same direction, but its p-value was not small, so this is at most a weak hint of a link between the category/g1/g2 group and logn, g3 or int. I would not call it a firmly established pattern, and I can't say which column carries it.

- origin: survey
- exploration: 346.8 bits saved, p = 3.89e-105
- held-out: 140.2 bits saved, z = 11.36, p = 6.92e-30 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
