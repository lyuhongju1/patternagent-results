# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. In the exploration part, sorting by g3 made g1, and g1 with g2, compress better than shuffled data. That link did not hold in the held-out part. It saved bits there, but not enough to rule out chance. The data therefore shows no reliable structure: no confirmed links between columns and no row-order structure. The g3 link may be a weak real effect that needs more data, or it may be chance.

## Confirmed (0)

## Failed confirmation (2)

- S16: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- F27: sort_by(bins=8,by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3) (held-out p = 6.15e-02)
