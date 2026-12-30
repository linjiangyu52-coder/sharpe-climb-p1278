# Reference-led joint book with a wider execution band

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1278/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/sharpe-climb-p1278/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Entry for the Sharpe-ratio climb desk round (Thursday 24 December 2026) on
[make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224): one
`DESK.json` naming the `sharpe-climb` campaign, beside this README and the
MIT `LICENSE`. The entry carries no work; the work goes to the campaign's
desk.

The change sent with this entry trusts the slower daily reference book
more at every layer: the reference blends toward the baseline sleeve
(`OUTER_HEAD_W` 0.6), the joint book holds closer to it with higher risk
aversion and a larger gross bonus (`REFERENCE` 110, `AVERSION` 56,
`GROSS_BONUS` 6.0e-5), and the hourly execution skips micro-trades under
three times round-trip cost (`BAND` 3.0). On the 32 public sample paths
(in-sample) it reads Sharpe 6.84 against the head's 6.70 at 0.94x the
turnover, mean gross 0.541.
