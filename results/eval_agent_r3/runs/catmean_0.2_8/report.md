# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was a link between g3 and cat. It looked strong in exploration. On the held-out part it pointed the same way but did not meet the confirmation threshold. A follow-up from the cat side did not support it. The other possible links, g1 with int and g1 with g2, stayed weak. The data show no reliable structure beyond what the single columns already contain. The g3–cat link is a lead that would need more data to settle.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.50e-02)
