# Pattern report (table)

Tests run on the exploration part: 27 (26 survey, 1 focused). Candidate threshold p < 3.70e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was a link between int and logn. It showed up in the exploration part but did not hold on the held-out part, so it is probably chance. The survey found nothing else that stood out. I found no reliable evidence of row-order structure or of links between columns. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- F27: sort_by(by=['int'],keep=['logn']) | permute_columns(cols=['int']) (held-out p = 1.00e+00)
