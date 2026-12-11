# 03 — API Test Cases

Use the actual route mount paths and payload schemas found in `server/`. The README lists the following route families; endpoint names below are based on that documentation and must be confirmed against source.

| ID | Endpoint (README) | Method | Test | Expected |
|---|---|---:|---|---|
| MF-API-001 | `/api/health` | GET | Request health check | Successful health response while server is available |
| MF-API-002 | `/api/auth/register` | POST | Valid patient/donor registration | Created response; safe user fields only |
| MF-API-003 | `/api/auth/register` | POST | Duplicate email | Validation/conflict response; no duplicate account |
| MF-API-004 | `/api/auth/login` | POST | Valid credentials | Token/session and safe user data returned |
| MF-API-005 | `/api/auth/login` | POST | Invalid credentials | Unauthorized response; no token |
| MF-API-006 | `/api/auth/demo-login` | POST | Each supported demo role | Correct demo identity/role returned |
| MF-API-007 | `/api/auth/me` | GET | No token | Unauthorized response |
| MF-API-008 | `/api/auth/me` | GET | Valid token | Current user returned |
| MF-API-009 | `/api/auth/profile` | PUT | Valid profile update | Updated profile persisted |
| MF-API-010 | `/api/campaigns` | GET | List campaigns | Correct paginated list and metadata |
| MF-API-011 | `/api/campaigns/featured` | GET | Featured campaigns | Only eligible featured campaigns returned |
| MF-API-012 | `/api/campaigns/:id` | GET | Existing ID | Correct campaign and permitted related data |
| MF-API-013 | `/api/campaigns/:id` | GET | Malformed/nonexistent ID | Controlled 400/404 response; no server crash |
| MF-API-014 | `/api/campaigns` | POST | Valid patient submission | Campaign saved with correct owner and initial status |
| MF-API-015 | `/api/campaigns/:id/hospital-review` | PUT | Authorized hospital review | Review saved; unauthorized role rejected |
| MF-API-016 | `/api/campaigns/:id/status` | PUT | Admin approval/suspension | Admin-only state change persists |
| MF-API-017 | `/api/donations/create-order` | POST | Valid eligible donation intent | Order intent created with correct amount/campaign |
| MF-API-018 | `/api/donations/verify-payment` | POST | Valid sandbox verification | One donation recorded and campaign total updated |
| MF-API-019 | `/api/donations/verify-payment` | POST | Repeat same verification | Idempotent behavior; no duplicate donation |
| MF-API-020 | `/api/donations/my-donations` | GET | Authenticated donor | Own donation history only |
| MF-API-021 | `/api/donations/receipt/:id` | GET | Own receipt | Receipt data matches donation |
| MF-API-022 | `/api/donations/receipt/:id` | GET | Another user's receipt ID | Forbidden/not found; no data leakage |
| MF-API-023 | `/api/donations/refund-request` | POST | Valid own donation request | Refund request created |
| MF-API-024 | `/api/:id/updates` | GET | Existing campaign timeline | Ordered updates returned |
| MF-API-025 | `/api/:id/updates` | POST | Authorized hospital milestone | Update created; unauthorized caller rejected |
| MF-API-026 | `/api/hospitals/dashboard` | GET | Hospital role | Hospital metrics returned |
| MF-API-027 | `/api/hospitals/verifications/:campaignId` | POST | Authorized verification | Verification saved |
| MF-API-028 | `/api/hospitals/patients` | GET | Hospital role | Only permitted patient roster returned |
| MF-API-029 | `/api/ngos/directory` | GET | Public request | Directory follows accreditation visibility rules |
| MF-API-030 | `/api/ngos/dashboard` | GET | NGO role | Own NGO metrics returned |
| MF-API-031 | `/api/ngos/allocations` | POST | Valid allocation | Allocation saved; balance updated atomically |
| MF-API-032 | `/api/ngos/transfer-case` | POST | Valid transfer | Transfer saved; balances consistent |
| MF-API-033 | `/api/admin/dashboard` | GET | Admin role | Dashboard metrics returned |
| MF-API-034 | `/api/admin/users` | GET | Admin role | User list returned without password/hash leakage |
| MF-API-035 | `/api/admin/users/:id/toggle-status` | PUT | Admin role | User status toggled |
| MF-API-036 | `/api/admin/refunds` | GET | Admin role | Refund queue returned |
| MF-API-037 | `/api/admin/refunds/:id` | PUT | Admin role | Refund decision saved |
| MF-API-038 | `/api/admin/audit-logs` | GET | Admin role | Audit records returned |
| MF-API-039 | `/api/admin/organizations` | GET | Admin role | Organization records returned |
| MF-API-040 | `/api/admin/organizations/:type/:id` | PUT | Admin role | Accreditation decision saved |

## API checks to apply to every applicable endpoint
1. Correct HTTP status code and response content type.
2. Response schema is stable and does not expose password hashes, secrets, tokens belonging to others, or unnecessary medical data.
3. Missing required fields produce a controlled 4xx response.
4. Invalid IDs and malformed JSON do not crash the server.
5. Authentication and role authorization are enforced server-side.
6. Database changes persist and are not duplicated on retries.
7. List endpoints handle empty results and pagination boundaries.
8. Error responses do not disclose stack traces or internal secrets in production mode.
9. CORS behavior matches configured frontend origin.
10. Rate limits apply to sensitive endpoints if configured.

## Note
The treatment endpoint is documented as `GET /:id/updates` and `POST /:id/updates` under the treatment route family. Confirm its actual mount path (for example `/api/treatment`) in the Express app before sending requests.
