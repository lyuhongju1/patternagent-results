# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No finding was confirmed. The one candidate was a link between g3 and cat, which was strong in the exploration part. On the held-out part it saved bits in the same direction but did not reach the required significance, so it stays unconfirmed. The follow-up from the cat side did not support it, and the other survey results were weak or null. There is no solid evidence of structure beyond the marginal shapes of the columns. Those are g2 with a heavy tail and logn that is skewed. The g3–cat link may be real but weak, and I can't claim it from this data.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.50e-02)
