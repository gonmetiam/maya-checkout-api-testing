# Maya Checkout — Payment API Testing Case Study

**Gon Metiam · Independent QA portfolio project · 29 December 2026**

Functional black-box testing of Maya's official payment sandbox using Postman and manual hosted checkout. This is an educational portfolio project, not an official Maya engagement, certification, or production assessment.

## Results

| Metric | Observed |
|---|---:|
| Unique scenarios executed | 20 |
| API scenarios passed | 17 / 17 |
| Hosted outcome scenarios passed | 3 / 3 (qualified) |
| Baseline automated assertions | 32 / 32 |
| Supplemental assertions | 4 / 4 |
| Confirmed product defects | 0 |

The 3 hosted scenarios verified success, insufficient balance and cancellation against their own backend records. The successful and failed payment flows used sandbox cards instead of e-wallets; the attempted e-wallet login was blocked by an account lockout. Cancellation was confirmed by the backend; the reopened result page displayed a generic Invalid Request message. A dedicated wallet flow and custom merchant redirect target were not validated.

## Coverage

- Checkout creation: valid PHP and decimal amounts.
- Negative validation: missing fields, invalid/zero/negative amount, missing/empty/oversized reference, malformed JSON.
- Authentication: absent or invalid credentials rejected.
- Transaction retrieval: by request reference number (RRN), payment ID and status.
- Hosted payment outcomes: successful card payment, insufficient balance and cancellation.

## Repository guide

| Artifact | Purpose |
|---|---|
| [Test plan](01-test-plan/test-plan.md) | Objectives, boundaries, approach and documentation |
| [Test cases](02-test-cases/test-cases.md) · [CSV](02-test-cases/test-cases.csv) | Expected vs actual, HTTP codes, timing and verdicts |
| [Postman collection](03-postman/Maya_Checkout.postman_collection.json) | 17 executable API requests |
| [Environment template](03-postman/Maya_Sandbox.postman_environment.json) | Empty local-only variables; no credentials |
| [Execution guide](03-postman/execution-guide.md) | Reproduction steps |
| [Findings](04-findings/findings.md) | Observations and limitations, not confirmed defects |
| [Evidence index](05-test-evidence/evidence-index.md) | Safe original screenshots and redacted text excerpts |
| [Test summary](06-test-summary/test-summary.md) | Final outcome, coverage and qualifications |

## Reproduce

1. Import the collection and empty environment in Postman.
2. Obtain official CHECKOUT-enabled sandbox credentials from Maya's [sandbox documentation](https://developers.maya.ph/reference/sandbox-credentials-and-cards). Enter key values locally only.
3. Run TC-01–14 individually. Generate a fresh checkout for every hosted scenario.
4. Complete the hosted payment using a documented sandbox payment method; retrieve only your own checkout's transaction via TC-15–17.

The shipped collection is the original executed v0.1 baseline. The final portfolio documentation is v1.0; stronger state-specific automated assertions are recommended as follow-up work, not claimed as executed. All evidence is from user-supplied screenshots, not a fresh API execution by the report authoring assistant.

## Data handling

Only safe original screenshots and manually transcribed, redacted evidence are included. Full IDs, reference numbers, token values, actual keys and checkout URLs are omitted. Do not commit populated environment exports or raw evidence to GitHub. No live payments were tested.
