# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no reliable structure. The one finding flagged as confirmed, g3 against cat, did not hold up in the held-out data, where it did worse than the shuffles. The other candidates failed confirmation. The links I suspected (cat with g1, logn with int, g2 with g1) and the row-order and cluster checks gave no reliable signal. The data looks like largely independent columns with no row-order structure. I could not rule out weak effects, since I ran only a small number of tests.

## Confirmed (1)

### S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

Sorting rows by g3 and keeping cat was flagged as confirmed, but I don't think it is a real pattern. On the held-out part, the sorted data compressed worse than the shuffles, which is the opposite of a pattern. The survey result for this test was also weak. I see no evidence that g3 and cat are linked, and I would treat this as a likely false positive.

- origin: survey
- exploration: 115.0 bits saved, p = 1.05e-159
- held-out: 16.2 bits saved, z = 3.76, p = 1.72e-04 (threshold 2.50e-03)

## Failed confirmation (3)

- S2: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 6.15e-02)
- S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 4.28e-03)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 9.23e-02)
