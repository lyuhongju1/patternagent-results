# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate was a link between the category column and g3. It looked promising in the exploration part but did not hold on the held-out part, so it is most likely chance. The other tests showed no reliable structure. That covers row order, links among the continuous columns, and links between the integer column and the others. The data look consistent with mostly independent columns. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S13: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 4.07e-01)
