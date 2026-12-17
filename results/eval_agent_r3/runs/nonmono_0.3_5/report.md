# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The two candidates were a possible link between g3 and g1, and a related one that also included int. Both failed on the held-out data. The g3–g1 candidate saved only a small amount there and did not reach the required significance, and the other saved essentially nothing. The survey and the focused tests found no reliable row-order structure, no reliable link between the categorical or ordinal columns and the continuous ones, and no reliable cluster structure. The g3–g1 signal may be a weak real effect, but this data does not support it. The data is consistent with mostly independent columns.

## Confirmed (0)

## Failed confirmation (2)

- F29: sort_by(by=['g3'],keep=['int', 'g1']) | permute_column(col=g3) (held-out p = 1.00e+00)
- F31: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 8.15e-02)
