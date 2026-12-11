# 04 — Security and Role-Based Access Test Cases

Run only in a local test environment using synthetic accounts and records.

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| MF-SEC-001 | Protected API without token | Call protected endpoint without Authorization | 401/appropriate denial | P0 |
| MF-SEC-002 | Invalid token | Send malformed/expired token | Request denied safely | P0 |
| MF-SEC-003 | Patient accesses admin API | Call admin endpoint as patient | 403/denied | P0 |
| MF-SEC-004 | Donor accesses hospital review | Call hospital review as donor | 403/denied | P0 |
| MF-SEC-005 | Hospital accesses admin controls | Call user-management endpoint as hospital | 403/denied | P0 |
| MF-SEC-006 | NGO accesses another NGO's private data | Request another NGO's dashboard/records | Denied or scoped to own organization | P0 |
| MF-SEC-007 | User reads another user's donations | Change donation/user identifier | No cross-user data returned | P0 |
| MF-SEC-008 | User reads another user's receipt | Request receipt belonging to another account | Denied/not found without leaking details | P0 |
| MF-SEC-009 | User edits another user's profile | Submit another user ID in update request | Server uses authenticated identity or rejects request | P0 |
| MF-SEC-010 | Patient modifies hospital review fields | Include privileged review/status fields in patient campaign payload | Privileged fields ignored/rejected | P0 |
| MF-SEC-011 | Mass assignment | Submit unexpected role, balance, approval, or ownership fields | Server does not permit privilege/data manipulation | P0 |
| MF-SEC-012 | Password storage | Inspect test DB user record | Password is hashed; plaintext absent | P0 |
| MF-SEC-013 | Response data minimization | Inspect auth/admin responses | No password hash or secret returned | P0 |
| MF-SEC-014 | Secret handling | Inspect tracked files and client bundle | No production secrets or private keys committed/exposed | P0 |
| MF-SEC-015 | Upload type validation | Upload disallowed file type in test | Rejected safely | P1 |
| MF-SEC-016 | Upload size limit | Upload file above configured maximum | Rejected with clear response | P1 |
| MF-SEC-017 | Upload filename safety | Upload filename with unusual characters | Stored safely; no path traversal | P0 |
| MF-SEC-018 | Upload authorization | Unauthenticated or wrong-role upload attempt | Denied | P0 |
| MF-SEC-019 | Medical document access | Request a private document URL as unrelated user | Access denied; no public exposure | P0 |
| MF-SEC-020 | XSS input | Submit harmless script-like text into fields in local test | Rendered as text/escaped; no script execution | P1 |
| MF-SEC-021 | NoSQL injection | Submit operator-shaped values in filters/login fields | Input is validated; query behavior remains safe | P0 |
| MF-SEC-022 | Rate limiting | Repeatedly call login in controlled test | Configured limit responds appropriately | P1 |
| MF-SEC-023 | Security headers | Inspect response headers | Helmet/configured headers present | P2 |
| MF-SEC-024 | CORS | Request from unapproved origin | Rejected according to policy | P1 |
| MF-SEC-025 | Logout/session expiry | Logout or use expired session | Protected actions require fresh authentication | P1 |
| MF-SEC-026 | Audit trail | Perform admin approval/status change | Actor, action, target and timestamp logged if audit logging is implemented | P1 |

## Required role matrix
Create a matrix from actual route middleware. For each endpoint record: anonymous, patient, donor, hospital, NGO, admin. Test both allowed and denied cases. A hidden frontend button is not authorization; the server must enforce permissions.
