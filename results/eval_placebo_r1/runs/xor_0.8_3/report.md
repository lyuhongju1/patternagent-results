# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data looks mostly like independent columns with no clear row-order structure. Targeted checks of g2 against g1 and g3, and of g2 and logn against cat, found nothing. One cluster-based result was marked confirmed by code, but its support is weak and inconsistent between the exploration and held-out parts, so it needs independent replication. The data shows no strong dependence between columns.

## Confirmed (1)

### S25: cluster(k=4,keep=['g3', 'logn', 'int'],on=['g1', 'g2', 'cat']) | permute_columns(cols=['g1', 'g2', 'cat'])

Rows were grouped into clusters using g1, g2 and cat, and then g3, logn and int were compared across the clusters. The code marks this as confirmed, but the evidence is weak. In the exploration part the clustered version compressed worse than the shuffles. In the held-out part the saving was small and not clearly beyond chance. It should be treated as a tentative lead and not as an established link between the clustering columns and the others.

- origin: survey
- exploration: 68.9 bits saved, p = 3.28e-04
- held-out: 41.6 bits saved, z = 3.22, p = 1.30e-03 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
