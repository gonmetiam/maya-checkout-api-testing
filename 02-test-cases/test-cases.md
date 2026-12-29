# Test cases — execution record

Executed in Maya sandbox on 29 December 2026. Expected negative cases remain exploratory where noted. HTTP and timing for hosted cases refer to API verification, not browser response time. See [evidence](../05-test-evidence/evidence-index.md).

| ID | Scenario | Method | Type | Expected | Basis | Actual | HTTP | Time (ms) | Assertions | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Create valid PHP checkout | POST | Positive | HTTP 200; checkoutId and HTTPS redirectUrl present. | Documented | Checkout created; ID and HTTPS redirect checks passed. | 200 | 297 | 2/2 | Pass |
| TC-02 | Create decimal PHP checkout | POST | Positive | HTTP 200; checkoutId and HTTPS redirectUrl present. | Hypothesis: decimal amount accepted | Decimal checkout created; ID and HTTPS redirect checks passed. | 200 | 174 | 2/2 | Pass |
| TC-03 | Missing totalAmount | POST | Negative | 4xx rejection; no successful checkout. | Required field | Rejected; no checkout success response. | 400 | 63 | 2/2 | Pass |
| TC-04 | Missing amount value | POST | Negative | 4xx rejection; no successful checkout. | Validation hypothesis | Rejected; no checkout success response. | 400 | 57 | 2/2 | Pass |
| TC-05 | Missing amount currency | POST | Negative | 4xx rejection; no successful checkout. | Validation hypothesis | Rejected; no checkout success response. | 400 | 61 | 2/2 | Pass |
| TC-06 | Non-numeric amount | POST | Negative | 4xx rejection; no successful checkout. | Validation hypothesis | Rejected; no checkout success response. | 400 | 55 | 2/2 | Pass |
| TC-07 | Negative amount | POST | Boundary | 4xx rejection; no successful checkout. | Validation hypothesis | Rejected; no checkout success response. | 400 | 72 | 2/2 | Pass |
| TC-08 | Zero amount | POST | Boundary | 4xx rejection; investigate if allowed. | Exploratory | Rejected; no checkout success response. | 400 | 140 | 2/2 | Pass |
| TC-09 | Missing request reference | POST | Negative | 4xx rejection; no successful checkout. | Required field | Rejected; no checkout success response. | 400 | 56 | 2/2 | Pass |
| TC-10 | Empty request reference | POST | Boundary | 4xx rejection; no successful checkout. | Documented minimum length 1 | Rejected; no checkout success response. | 400 | 54 | 2/2 | Pass |
| TC-11 | Reference exceeds 36 characters | POST | Boundary | 4xx rejection; no successful checkout. | Documented maximum length 36 | Rejected; no checkout success response. | 400 | 55 | 2/2 | Pass |
| TC-12 | Malformed JSON | POST | Negative | 4xx rejection; no successful checkout. | Validation hypothesis | Rejected; no checkout success response. | 400 | 134 | 2/2 | Pass |
| TC-13 | No authentication | POST | Authentication | HTTP 401 or 403; no checkout. | Auth rejection hypothesis | Authentication rejected. | 401 | 42 | 1/1 | Pass |
| TC-14 | Invalid authentication | POST | Authentication | HTTP 401 or 403; no checkout. | Auth rejection hypothesis | Authentication rejected. | 401 | 41 | 1/1 | Pass |
| TC-15 | Retrieve own payment by RRN | GET | Positive | HTTP 200; array contains matching own reference. | Documented response shape | Matching RRN found; PAYMENT_SUCCESS, isPaid true, PHP 100. | 200 | 167 | 2/2 | Pass |
| TC-16 | Retrieve own payment by ID | GET | Positive | HTTP 200; payment record corresponds to own reference. | Documented retrieval | Matching payment record and RRN; PAYMENT_SUCCESS, isPaid true. | 200 | 171 | 2/2 | Pass |
| TC-17 | Retrieve own payment status | GET | Positive | HTTP 200; status agrees with own payment details. | Documented retrieval; compare manually | Returned status PAYMENT_SUCCESS, matching hosted receipt and payment record. | 200 | 150 | 2/2 | Pass |
| TC-18 | Successful sandbox payment | Manual | End-to-end | Hosted checkout reports success; API status agrees. | Documented sandbox success account/card | Hosted receipt showed PHP 100 success using sandbox Mastercard; TC-15–17 corroborate. Wallet attempt blocked by lockout. | 200 (verification) | 167 (TC-15) | Manual + linked TC-15–17 | Pass (card substitute) |
| TC-19 | Insufficient balance sandbox payment | Manual | End-to-end | Hosted checkout reports failure; API status agrees. | Documented sandbox decline test card; substituted for planned wallet | Hosted page showed insufficient balance; sandbox Visa + 3DS; API PAYMENT_FAILED, isPaid false, PY0105. Card substituted for wallet. | 200 (verification) | 163 | 2/2 supplemental TC-15 | Pass (card substitute) |
| TC-20 | Cancel hosted checkout | Manual | End-to-end | Cancellation reflected in API; observe hosted exit/redirect separately. | Documented cancellation flow | Back to Merchant redirected to maya.ph; API PAYMENT_CANCELLED, isPaid false. Reopened result link showed Invalid Request, not explicit cancellation confirmation. | 200 (verification) | 144 | 2/2 supplemental TC-15 | Pass (backend; UI observation) |
