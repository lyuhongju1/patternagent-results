# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is sequential and sits in g3: its values depend on row position. No other column showed row-order structure. The survey found no reliable links between columns, though the tests were limited. The data does not show what kind of order effect g3 has, such as trend, autocorrelation or a level shift, because the tests only detect that it exists.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole is not in random row order: shuffling whole rows makes it compress worse. Follow-up tests on single columns trace this to g3 alone.

- origin: survey
- exploration: 190.3 bits saved, p = 3.21e-11
- held-out: 81.9 bits saved, z = 4.34, p = 1.40e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order, such as drift or neighbouring rows having similar values. It compresses better in its given order than in shuffled order, and this held on the held-out data.

- origin: focused
- exploration: 122.4 bits saved, p = 9.70e-71
- held-out: 33.2 bits saved, z = 6.44, p = 1.18e-10 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
