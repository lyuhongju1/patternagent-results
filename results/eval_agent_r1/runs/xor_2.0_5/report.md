# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real link between the g1/g2 plane and g3. Rows fall into regions of g1-g2 space, and g3 behaves differently in each region. This was confirmed on held-out data. Tests on logn and int separately found no link to the grouping, and the row-order and single-column sort tests found nothing. The tests do not show the exact form of the g3 dependence, for example a shift in mean or in spread. They also do not show whether the groups are real clusters or a smooth gradient.

## Confirmed (3)

### S26: cluster(k=4,keep=['logn', 'g3', 'int'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

Grouping rows by similarity in the category, g1 and g2 columns gives groups in which logn, g3 and int are more compressible than when those three columns are shuffled away from the grouping columns. The grouping columns therefore carry information about the other columns. The follow-up tests point to g3 as the main carrier of this information.

- origin: survey
- exploration: 346.8 bits saved, p = 3.89e-105
- held-out: 140.2 bits saved, z = 11.36, p = 6.92e-30 (threshold 3.33e-03)

### F27: cluster(k=4,keep=['logn', 'cat', 'g3', 'int'],on=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Grouping rows by g1 and g2 alone is enough to make the remaining columns (logn, category, g3, int) compress better than a shuffle that breaks their link to g1 and g2. The g1-g2 plane has structure, with distinct regions that go with different behaviour in the other columns. Other tests suggest g3 is the main column that follows the regions.

- origin: focused
- exploration: 896.0 bits saved, p < 1e-300
- held-out: 220.7 bits saved, z = 13.62, p = 2.89e-42 (threshold 3.33e-03)

### F29: cluster(k=4,keep=['g3'],on=['cat', 'g1', 'g2']) | permute_columns(cols=['cat', 'g1', 'g2'])

The value of g3 depends on which group a row falls in when rows are grouped by category, g1 and g2. Within a group g3 is more regular than when it is shuffled away from those columns. This is the clearest single-column link found.

- origin: focused
- exploration: 224.2 bits saved, p = 2.87e-274
- held-out: 89.2 bits saved, z = 21.27, p = 2.31e-100 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
