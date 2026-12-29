# Evidence index

Original screenshots provided by the tester were reviewed. Safe originals are retained below; sensitive screenshots are deliberately not distributed with this public-ready package. The [redacted excerpts](redacted-response-excerpts.md) are manually transcribed from the original screenshots, not generated or altered screenshots.

| Case | Included evidence | Observation |
|---|---|---|
| TC-01 | [Request](screenshots/TC-01_Request.webp), [Results](screenshots/TC-01_Results.webp) | HTTP 200, 2/2 assertions |
| TC-02 | [Request](screenshots/TC-02_Request.webp), [Results](screenshots/TC-02_Results.webp) | HTTP 200, 2/2 assertions |
| TC-03 | [Request](screenshots/TC-03_Request.webp), [Results](screenshots/TC-03_Results.webp) | HTTP 400, 2/2 assertions |
| TC-04 | [Request](screenshots/TC-04_Request.webp), [Results](screenshots/TC-04_Results.webp) | HTTP 400, 2/2 assertions |
| TC-05 | [Request](screenshots/TC-05_Request.webp), [Results](screenshots/TC-05_Results.webp) | HTTP 400, 2/2 assertions |
| TC-06 | [Request](screenshots/TC-06_Request.webp), [Results](screenshots/TC-06_Results.webp) | HTTP 400, 2/2 assertions |
| TC-07 | [Request](screenshots/TC-07_Request.webp), [Results](screenshots/TC-07_Results.webp) | HTTP 400, 2/2 assertions |
| TC-08 | [Request](screenshots/TC-08_Request.webp), [Results](screenshots/TC-08_Results.webp) | HTTP 400, 2/2 assertions |
| TC-09 | [Request](screenshots/TC-09_Request.webp), [Results](screenshots/TC-09_Results.webp) | HTTP 400, 2/2 assertions |
| TC-10 | [Request](screenshots/TC-10_Request.webp), [Results](screenshots/TC-10_Results.webp) | HTTP 400, 2/2 assertions |
| TC-11 | [Request](screenshots/TC-11_Request.webp), [Results](screenshots/TC-11_Results.webp) | HTTP 400, 2/2 assertions |
| TC-12 | [Request](screenshots/TC-12_Request.webp), [Results](screenshots/TC-12_Results.webp) | HTTP 400, 2/2 assertions |
| TC-13 | [Request](screenshots/TC-13_Request.webp), [Results](screenshots/TC-13_Results.webp) | HTTP 401, 1/1 assertions |
| TC-14 | [Request](screenshots/TC-14_Request.webp), [Results](screenshots/TC-14_Results.webp) | HTTP 401, 1/1 assertions |
| TC-15 | [Request](screenshots/TC-15_Request.webp), [Results](screenshots/TC-15_Results.webp) | HTTP 200, 2/2 assertions |
| TC-16 | [Request](screenshots/TC-16_Request.webp), [Results](screenshots/TC-16_Results.webp) | HTTP 200, 2/2 assertions |
| TC-17 | [Request](screenshots/TC-17_Request.webp), [Results](screenshots/TC-17_Results.webp) | HTTP 200, 2/2 assertions |
| TC-18 | [Wallet lockout](screenshots/TC-18_Ewallet_Account_Locked.webp), [success excerpt](redacted-response-excerpts.md#tc-18-successful-hosted-card-payment) | Wallet blocked; card receipt success validated |
| TC-19 | [Sandbox authentication screen](screenshots/TC-19_3DS_Authentication.webp), [failure excerpt](redacted-response-excerpts.md#tc-19-insufficient-balance) | Insufficient balance, PY0105 |
| TC-20 | [Merchant destination](screenshots/TC-20_Merchant_Redirect.webp), [cancellation excerpt](redacted-response-excerpts.md#tc-20-cancellation) | Backend PAYMENT_CANCELLED; generic result page |

TC-15–17 response bodies (and hosted receipt/failure/cancellation screenshots with unique identifiers) were reviewed but not included as images because they display transaction IDs, references, checkout URL parameters or payment tokens. The destination image alone is not proof of cancellation; the backend excerpt is the relevant verification. Use raw originals privately if a reviewer needs to audit the redactions.
