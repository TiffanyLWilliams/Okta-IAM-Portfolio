# Okta identity lifecycle and role-based access

**Tiffany L. Williams · December 17, 2026 · Northstar Medical Group (simulated)**

Could I give a new Finance employee the right application tile through group membership, remove it when the employee left, and verify the change in Okta?

## What I tested

| Stage | Action | Result |
| --- | --- | --- |
| Onboarding | Created a test identity and worked through sign-in, MFA and password administration. | The employee had an active Okta account. |
| Assignment | Assigned the Finance Portal bookmark to the Finance group and added the employee. | Group membership provided the application assignment. |
| Offboarding | Removed the employee from Finance and checked the application list. | No assigned applications remained. |
| Deactivation | Deactivated the account and reviewed the System Log. | The account was deactivated and the log recorded session termination. |

## What the evidence shows

Removing a bookmark from a dashboard and ending an Okta session answer different questions. I checked the application list for remaining assignments and the System Log for the actions Okta recorded. The Finance Portal was a bookmark, so this test did not establish federated sign-on or verify access inside an external finance system.

Only sanitized lab evidence is included. The original photographs and account identifiers are excluded.

### Grant access

![The Finance group provided the application tile.](01-assignment.png)

### Revoke access

![I checked the employee record after offboarding.](02-offboarding.png)

### Verify the audit trail

![Okta System Log results from the lab notes.](03-audit.png)
