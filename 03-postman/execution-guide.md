# Execution guide

## First request
1. Open https://developers.maya.ph/reference/sandbox-credentials-and-cards and select a sandbox party that explicitly supports CHECKOUT.
2. Import both JSON files into Postman and select Maya Sandbox (local only). Set **local** values for maya_public_key and maya_secret_key from that same party. Never share/export populated environment values.
3. Select TC-01. Inspect the URL: https://pg-sandbox.paymaya.com/checkout/v1/checkouts. Authorization is Basic Auth, public key as username and blank password. Body contains PHP 100 and an automatically generated unique request reference.
4. Send once. Expected HTTP 200 and checkoutId / redirectUrl. Verify Test Results. Take a screenshot after hiding key, full IDs, URL query/token and sensitive data.
5. If blocked or failed, record actual response; do not mark passed. Confirm sandbox party and documentation before retrying.

## Manual hosted flows (TC-18, 19, 20)
For each scenario create a fresh TC-01 checkout and save its unique own_rrn privately. Open only its returned HTTPS sandbox checkout link. Verify you are on Maya's sandbox before entering any information. Use an official sandbox card or documented successful test wallet for TC-18; use a documented insufficient-balance sandbox card or wallet for TC-19 if available; use the cancel option for TC-20 if presented. Do not top up balances, use personal wallets/cards or pay real money. Record the on-screen outcome and check own transaction status. If unavailable or unclear, record Blocked or Not executed rather than inventing a result. Checkout links expire; create a fresh session when needed. Finish each manual scenario and its retrieval before starting another.

## Retrieve own transaction
After hosted flow, run TC-15 with the same own_rrn and sandbox party. Verify array entries match your own reference; if empty, record observation and investigate. From the matching result only, copy the returned payment identifier into own_payment_id locally. Do not assume checkout ID is payment ID. In the observed case, TC-17 returned the field `status`; its exact value was compared manually. Run TC-16 then TC-17, compare status with actual hosted outcome. If response uses different field names from sample assumptions, inspect official response examples and adjust assertions with a documented reason. Never query another sandbox user's record.

## Remaining API tests
Run TC-02 through TC-14 individually at a modest pace; TC-02 replaces stored reference. Some negative expectations are exploratory. Inspect response details; log discrepancies and distinguish undocumented behavior from confirmed defects. The collection uses deliberately invalid credentials only in sandbox. Do not run on a production hostname.

## Evidence and publication
Record HTTP status, observed fields, test outcome and date/time; sanitize screenshots and response snippets. Keep actual keys, full payment identifiers, checkout links, card details and populated environment files private. Export only the clean template and collection with placeholder variables. Update summary from actual results. No production test is authorized. The final results are based on the tester’s submitted sandbox evidence.

## Optional automation
Once the individual requests work, run the checkout folder in Postman Collection Runner or Newman (local credentials supplied privately). Do not run hosted-flow-dependent retrieval as an unattended suite. Treat skipped tests as not executed, not as passes.
