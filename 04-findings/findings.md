# Findings and observations

No confirmed Maya product defects were established. The following are observed sandbox behavior and test limitations, not independently reproduced defect reports.

| ID | Related case | Actual observation | Classification | Disposition |
|---|---|---|---|---|
| OBS-01 | TC-18 | Hosted e-wallet login displayed an account-locked message after invalid login attempts (as stated by the page). | Sandbox access limitation; cause not independently verified | Used a documented sandbox Mastercard instead; successful card path passed. Wallet success remains untested. |
| OBS-02 | TC-19 | Planned wallet-based insufficient-balance path was replaced with a sandbox Visa card. | Test scope adjustment | 3DS screen displayed; hosted failure and backend PY0105 matched. Wallet-specific decline not tested. |
| OBS-03 | TC-20 | Back to Merchant led to maya.ph; reopening the result URL displayed Invalid Request / invalid or expired link. | UI/redirect observation; no confirmed defect | Backend indicated PAYMENT_CANCELLED and isPaid false. No custom redirect target tested, nor dedicated cancellation confirmation screen established. |

## Suggested future tests
- Retest wallet success and insufficient balance when official sandbox accounts are available.
- Define dedicated sandbox success/failure/cancel redirect URLs and verify each exact destination.
- Strengthen status assertions to verify the exact observed `status` field and expected payment state, rather than only non-empty JSON.
- Add documented error code assertions for input rejections, where the API contract supports them. Test maximum allowed reference length separately for full boundary coverage.

Do not treat a successful HTTP retrieval as a successful payment: payment outcome is determined from the response state and related fields.
