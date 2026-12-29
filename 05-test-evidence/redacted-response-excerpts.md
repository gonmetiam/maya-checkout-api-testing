# Redacted response excerpts

Manually transcribed selected fields from the supplied screenshots, 29 December 2026. Only the shown fields are represented; omitted fields are not asserted absent. Identifiers use consistent labels, not real IDs. These are not full response payloads.

## TC-15 — retrieval by RRN

HTTP 200, 167 ms, 2/2 assertions.

```json
[
  {
    "id": "[SUCCESS_PAYMENT_ID]",
    "isPaid": true,
    "status": "PAYMENT_SUCCESS",
    "amount": "100",
    "currency": "PHP",
    "requestReferenceNumber": "[SUCCESS_RRN]"
  }
]
```

## TC-16 — retrieval by payment ID

HTTP 200, 171 ms, 2/2 assertions. The original payment ID and RRN matched TC-15.

```json
{
  "id": "[SUCCESS_PAYMENT_ID]",
  "isPaid": true,
  "status": "PAYMENT_SUCCESS",
  "amount": "100",
  "currency": "PHP",
  "requestReferenceNumber": "[SUCCESS_RRN]"
}
```

## TC-17 — retrieval of status

HTTP 200, 150 ms, 2/2 assertions. Exact status manually reconciled with TC-15/16.

```json
{
  "id": "[SUCCESS_PAYMENT_ID]",
  "status": "PAYMENT_SUCCESS"
}
```

## TC-18 successful hosted card payment

- Page title: Payment Successful.
- Total paid: PHP 100.00.
- Method: Mastercard sandbox card.
- Payment date: 29 Dec 2026.
- Original checkout ID and displayed transaction reference correlate with TC-15–17.
- Separate e-wallet attempt returned an account-locked message.

## TC-19 insufficient balance

Hosted checkout displayed Insufficient balance and error code PY0105. The mock authentication screen displayed PHP 100. The matching retrieval via TC-15 returned HTTP 200, 163 ms, 2/2 assertions.

```json
[
  {
    "id": "[FAILED_PAYMENT_ID]",
    "isPaid": false,
    "status": "PAYMENT_FAILED",
    "amount": "100",
    "currency": "PHP",
    "requestReferenceNumber": "[FAILED_RRN]",
    "errorCode": "PY0105",
    "errorMessage": "[PY0105] Account has insufficient balance to perform this transaction."
  }
]
```

The hosted failure reference and backend reference matched in the original evidence.

## TC-20 cancellation

The user reported clicking Back to Merchant; a destination screenshot showed maya.ph. Reopening the result URL displayed Invalid Request with a message indicating an invalid or expired link. The matching backend retrieval via TC-15 returned HTTP 200, 144 ms, 2/2 assertions.

```json
[
  {
    "id": "[CANCELLED_PAYMENT_ID]",
    "isPaid": false,
    "status": "PAYMENT_CANCELLED",
    "amount": "100",
    "currency": "PHP",
    "requestReferenceNumber": "[CANCELLED_RRN]"
  }
]
```

Backend cancellation is verified; a dedicated UI cancellation confirmation is not established.
