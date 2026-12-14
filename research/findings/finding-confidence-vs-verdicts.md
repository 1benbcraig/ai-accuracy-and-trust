# Finding: Claude's confidence score vs. the Verifier's verdicts (10/20)

*Ben (10/20) asked: "Can we see a correlation between low confidence scores and unsettled/contradicted claims?" Ben asked for this to go in the guide (section 5, test results). Claude's analysis of the branch A log; findings only, not a decision. Not a controlled test.*

**Data:** `trust-app-a/log.jsonl`, 9/24 to 10/20. 579 claims had both a Replier confidence score and a Verifier verdict. Left out of the table: opinions, replies that couldn't be read, and claims with no verdict.

| Claude's confidence | Contradicted, disagree or unsettled | Contradicted only | No reliable source | Supported |
|---|---|---|---|---|
| Below 80 (78 claims) | 19% (15) | 17% (13) | 41% (32) | 40% (31) |
| 80–89 (197) | 9% (17) | 3% (6) | 19% (37) | 73% (143) |
| 90–94 (119) | 3% (3) | 1% (1) | 11% (13) | 87% (103) |
| 95 and up (85) | 6% (5) | 1% (1) | 9% (8) | 85% (72) |

**Reading:** lower confidence goes with more pushback from sources and more "no reliable source." Claims scored below 80 were contradicted roughly 15 times as often as claims scored 90 and up. Above 90 the score stops tracking: 90–94 and 95+ look about the same.

**Caveats:**
- 6 of the 13 low-score Contradicted claims came from the Cowork merger question, asked several times. Without it, the low band is still clearly the worst.
- The log mixes models (Haiku 4.5 before 10/8, Sonnet 5.5 after) and many code changes.
- Opinions cluster in the low band: 25 of the 104 claims scored below 80 were opinions (left out above).
- 49 claims scored 95+ had unreadable Verifier replies (an early bug) and are left out.
- Mostly easy questions; the same questions were sometimes asked more than once.

**Bears on:** known-gaps #14 (confidence score feels disconnected) and Claude's mismatch idea that Ben liked but hasn't decided (call out high confidence + Contradicted, or low confidence + Supported).
