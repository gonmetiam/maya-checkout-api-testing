# Test execution summary — v1.0

**Execution date:** 29 December 2026 (test operator's local date)  
**Environment:** Maya payment sandbox, Postman desktop, Chrome hosted checkout; exact application versions not recorded.

| Metric | Count |
|---|---:|
| Unique planned cases | 20 |
| Unique executed cases | 20 |
| Passed API cases | 17 |
| Passed hosted outcome cases (qualified) | 3 |
| Failed cases against final outcome scope | 0 |
| Blocked cases against final outcome scope | 0 |
| Baseline Postman assertions passed | 32 / 32 |
| Supplemental Postman assertions passed | 4 / 4 |
| Confirmed defects | 0 |
| Sandbox access limitation | 1 |

The 20/20 outcome pass count is based on the revised scope: card substitution for wallet use, and backend-confirmed cancellation with a UI observation. This is not evidence of a wallet-specific pass or a full merchant redirect test. The original wallet success attempt was blocked and not counted as a separate unique scenario. The planned wallet decline path was not executed.

## Breakdown

| Coverage | Cases | Evidence |
|---|---:|---|
| Valid checkout creation | 2 | HTTP 200; two assertions per case |
| Input rejection | 10 | HTTP 400; two assertions per case |
| Authentication | 2 | HTTP 401; one assertion per case |
| Payment retrieval/status | 3 | HTTP 200; two assertions per case |
| Manual hosted outcomes | 3 | Hosted observations + matching API states |

TC-19 and TC-20 were verified by repeating TC-15; the four supplementary assertions are separate from 32 baseline assertions. TC-18 shares the successful payment evidence with TC-15–17. TC-17 checks nonempty JSON automatically; exact status agreement was manually inspected. The 17 baseline requests returned within 41–297 ms in their captured examples; these are single observations, not a latency benchmark.

No confirmed production findings, no live payments, no webhook/refund/load tests. Results are based on actual screenshots supplied by the tester; no independent network rerun was performed during package assembly.
