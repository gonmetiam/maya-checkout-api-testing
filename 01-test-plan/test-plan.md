# Test plan

## Objective
Verify checkout creation, input validation, authentication, transaction retrieval and hosted checkout behavior against documented sandbox contracts.

## Scope
- POST /checkout/v1/checkouts with the public sandbox key.
- GET /payments/v1/payment-rrns/{rrn} and /payments/v1/payments/{paymentId} with the secret sandbox key.
- GET /payments/v1/payments/{paymentId}/status with the public sandbox key.
- Hosted checkout (success, insufficient balance, cancellation), using documented sandbox test credentials only. Card paths substituted for the planned wallet scenarios; cancellation verified via backend.

Excluded: live payments, load tests, vulnerability scanning, refunds, webhooks, other users' data, real personal information.

## Method
Black-box functional API testing, boundary analysis, positive and negative validation, light schema checks, manual state reconciliation. Use synthetic test references unique to each checkout. Capture HTTP status and response fields; compare observed behavior with source docs. Exploratory expectations are hypotheses, not established API requirements. Use modest sequential traffic.

## Environment
Postman desktop, Maya sandbox host (hardcoded in the collection), browser for hosted checkout. Execution recorded on 29 December 2026; exact application versions not recorded. Shared sandbox behavior may vary; record unavailable payment methods as blocked. Never use a real Maya wallet/card.

## Entry / exit
Entry: import valid files; approved sandbox credentials; verify host. Exit: every case executed or justified blocked; reconcile evidence, log reproducible deviations, redact artifacts. A failure is not automatically a Maya defect.

## Reference documentation
- https://developers.maya.ph/reference/createv1checkout
- https://developers.maya.ph/reference/accept-one-time-payment-using-maya-checkout
- https://developers.maya.ph/reference/sandbox-credentials-and-cards
- https://developers.maya.ph/reference/getpaymentviarequestreferencenumber-1
- https://developers.maya.ph/reference/getpaymentviapaymentid-1
- https://developers.maya.ph/reference/getpaymentstatusviapaymentid-1
