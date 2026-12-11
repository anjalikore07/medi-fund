# 07 — Test Data and Execution Log

## Safety
Use synthetic names, fictional case descriptions, and dummy documents created solely for testing. Do not use real patient records, real identity documents, real payment details, or real contact information. Do not reuse production credentials.

## README demo accounts
The repository README documents demo logins, with a shared demo password. Source inspection of `server/src/seed/seedData.js` and `server/src/controllers/authController.js` confirms:
- Hospital: `hospital@medifund.org` / `password123` (seeded)
- NGO: `ngo@medifund.org` / `password123` (seeded)
- Patient: `patient@medifund.org` / `password123` (seeded)
- Donor: `donor@medifund.org` / `password123` (seeded)
- Admin: `seedData.js` seeds `ADMIN_EMAILS[0]` and `ADMIN_EMAILS[1]` (defaulting to `reshmagujjuka4@gmail.com` and `anjalikore775@gmail.com`) rather than `admin@medifund.org` unless `ADMIN_EMAILS` is overridden. Demo login (`POST /api/auth/demo-login`) is disabled (`403`).

Do not publish or retain demo credentials in a production environment. All execution below ran strictly against a dedicated local test database (`mongodb://127.0.0.1:27017/medifund_test`).

## Suggested synthetic records
| Data ID | Purpose | Example |
|---|---|---|
| TD-001 | Patient account | `patient.test01@example.test` |
| TD-002 | Donor account | `donor.test01@example.test` |
| TD-003 | Hospital account | `hospital.test01@example.test` |
| TD-004 | NGO account | `ngo.test01@example.test` |
| TD-005 | Admin account | Local seeded test admin account |
| TD-006 | Campaign | Fictional campaign title: `Sample Cardiac Care Case` |
| TD-007 | Campaign | Fictional campaign title: `Sample Pediatric Treatment Case` |
| TD-008 | Donation | `500` INR (sandbox test order) |
| TD-009 | Upload | Harmless synthetic PDF (`%PDF-1.4` test payload, no PII) |
| TD-010 | Invalid upload | Disallowed `.exe` / 0-byte / spoofed MIME test payload |

## Execution status values
- `NOT RUN` — not yet executed.
- `PASS` — executed and expected result observed.
- `FAIL` — executed and actual result differs from expected.
- `BLOCKED` — could not execute due to environment/dependency.
- `NOT IMPLEMENTED` — source code confirms feature is absent.
- `NEEDS REVIEW` — behavior is ambiguous and needs product clarification.

## Execution log

| Test ID | Build/commit | Date | Tester | Status | Actual result / evidence | Defect ID |
|---|---|---|---|---|---|---|
| MF-F-001 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-002 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-003 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-004 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-005 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-006 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-007 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-008 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-009 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser test blocked (Chrome DevToolsActivePort missing). Source defect found: CampaignDetailPage.jsx reads donorsRes.data.donors whereas GET /api/donations/campaign/:id returns key 'donations'. | DEF-027 |
| MF-F-010 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-011 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-012 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-013 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-014 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | NOT IMPLEMENTED | NOT IMPLEMENTED — Demo login UI is absent from LoginPage.jsx and POST /api/auth/demo-login returns 403 disabled. |  |
| MF-F-015 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-016 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-017 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | NOT IMPLEMENTED | NOT IMPLEMENTED — No user profile view page exists in App.jsx or DashboardLayout.jsx (API GET /api/auth/me exists). |  |
| MF-F-018 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | NOT IMPLEMENTED | NOT IMPLEMENTED — No user profile edit form exists in App.jsx or DashboardLayout.jsx (API PUT /api/auth/profile exists). |  |
| MF-F-019 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-020 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-021 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-022 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-023 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-024 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-025 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-026 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-027 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-028 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-029 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-030 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-031 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-032 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-033 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-034 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-035 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser test blocked (Chrome DevToolsActivePort missing). Source note: RefundRequestsPage exists at /admin/refunds, but DashboardLayout.jsx admin sidebar omits links to /admin/refunds and /admin/audit-logs. | DEF-028 |
| MF-F-036 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-037 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-038 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-039 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-040 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-041 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser test blocked (Chrome DevToolsActivePort missing). Source defect found: NgoPages.jsx CaseTransfersPage expects data.otherNgos, which GET /api/ngos/dashboard does not return (returns leaderboard instead), leaving destination NGO dropdown empty. | DEF-026 |
| MF-F-042 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-043 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-044 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-045 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-046 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-047 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser test blocked (Chrome DevToolsActivePort missing). Source note: AuditLogsPage exists at /admin/audit-logs, but DashboardLayout.jsx admin sidebar omits link to /admin/audit-logs. | DEF-028 |
| MF-F-048 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-049 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-050 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-051 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-F-052 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-API-001 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/health -> 200, status=online |  |
| MF-API-002 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/auth/register -> 201, has_token=True, no_passwordHash=True |  |
| MF-API-003 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Duplicate register -> 400: {'success': False, 'message': 'An account with this email already exists.'} |  |
| MF-API-004 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/auth/login -> 200, token=True |  |
| MF-API-005 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Invalid login -> 401: Invalid credentials. |  |
| MF-API-006 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | NOT IMPLEMENTED | POST /api/auth/demo-login explicitly disabled (403: Demo login is disabled. Please sign in with registered credentials.) |  |
| MF-API-007 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/auth/me no token -> 401 |  |
| MF-API-008 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/auth/me valid token -> 200 |  |
| MF-API-009 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | PUT /api/auth/profile -> 200 |  |
| MF-API-010 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/campaigns -> 200, count=5, total=5 |  |
| MF-API-011 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/campaigns/featured -> 200, statuses=['approved'] |  |
| MF-API-012 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/campaigns/:id -> 200 |  |
| MF-API-013 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Malformed ID -> 404, nonexistent ID -> 404 |  |
| MF-API-014 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/campaigns -> 201, status=approved, verifiedByHospital=True |  |
| MF-API-015 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Hospital review -> 200, donor rejected -> 403 |  |
| MF-API-016 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Admin status change -> 200, patient rejected -> 403 |  |
| MF-API-017 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/donations/create-order -> 200, orderId=True |  |
| MF-API-018 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | verify-payment -> 200, raised 100499 -> 100999 |  |
| MF-API-019 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Replay verify-payment -> 200, alreadyProcessed=True, raised=100999 |  |
| MF-API-020 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/donations/my-donations -> 200, count=3, all_own=True |  |
| MF-API-021 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/donations/receipt/:id -> 200, receiptNo=MF-2026-CEE660FBD17E44A68F2A6D6A |  |
| MF-API-022 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Other donor receipt -> 403 (note: anonymous receipt -> 200) |  |
| MF-API-023 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/donations/refund-request -> 201 |  |
| MF-API-024 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/treatment/:id/updates -> 200, count=1 |  |
| MF-API-025 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/treatment/:id/updates -> 201, donor rejected -> 403 |  |
| MF-API-026 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/hospitals/dashboard -> 200 |  |
| MF-API-027 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/hospitals/verifications/:campaignId -> 200 |  |
| MF-API-028 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/hospitals/patients -> 200, count=8 |  |
| MF-API-029 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/ngos/directory -> 200, count=2 |  |
| MF-API-030 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/ngos/dashboard -> 200, pool=175000, allocated=58500 |  |
| MF-API-031 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/ngos/allocations -> 201, allocated 58500 -> 59500 |  |
| MF-API-032 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | POST /api/ngos/transfer-case -> 201 |  |
| MF-API-033 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/admin/dashboard -> 200 |  |
| MF-API-034 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/admin/users -> 200, count=11, no_hash=True |  |
| MF-API-035 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | PUT /api/admin/users/:id/toggle-status -> 200 |  |
| MF-API-036 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/admin/refunds -> 200 |  |
| MF-API-037 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | PUT /api/admin/refunds/:id -> 200 |  |
| MF-API-038 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/admin/audit-logs -> 200, count=30 |  |
| MF-API-039 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | GET /api/admin/organizations -> 200 |  |
| MF-API-040 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | PUT /api/admin/organizations/:type/:id -> 200 |  |
| MF-SEC-001 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Protected /api/auth/me without token -> 401 |  |
| MF-SEC-002 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Malformed JWT -> 401 |  |
| MF-SEC-003 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Patient calling admin/status -> 403 |  |
| MF-SEC-004 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Donor calling hospital-review -> 403 |  |
| MF-SEC-005 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Hospital accessing /api/admin/users -> 403 |  |
| MF-SEC-006 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Second NGO dashboard scoped to own NGO (6b1c21172a6c1c638d2d5680 != 6b1c2114f2df6c7eae7c9674) |  |
| MF-SEC-007 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Other donor querying with ?donorId leaked=False |  |
| MF-SEC-008 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Authenticated other user denied (403), but unauthenticated GET /receipt/:id returned 200! | DEF-004 |
| MF-SEC-009 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Profile edit with other user id/role -> target unchanged, caller role=patient |  |
| MF-SEC-010 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Patient-created campaign automatically got status=approved, verifiedByHospital=True without hospital review! | DEF-001 |
| MF-SEC-011 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Mass assignment check on Campaign: raisedAmount=0, verifiedByHospital=True |  |
| MF-SEC-012 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | All 11 DB users use bcrypt passwordHash=True |  |
| MF-SEC-013 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Auth and admin responses omit passwordHash=True |  |
| MF-SEC-014 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | No .env tracked in Git and no secrets in client/dist bundle; however server/src/ contains hardcoded dev fallback secrets when env vars are unset (server.js/auth.js/authController.js/donationController.js). | DEF-021 |
| MF-SEC-015 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Disallowed .exe upload -> 500 | DEF-024 |
| MF-SEC-016 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | 11MB upload (>10MB limit) -> 400 |  |
| MF-SEC-017 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Traversal filename stored as /uploads/file-1797005591466-318165689.pdf |  |
| MF-SEC-018 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Unauthenticated POST /api/documents/upload -> 200 | DEF-002 |
| MF-SEC-019 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Unauthenticated GET /uploads/file-1797005591466-318165689.pdf -> 200 (static /uploads exposed without auth!) | DEF-003 |
| MF-SEC-020 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser XSS check blocked (Chrome remote debugging DevToolsActivePort not active); static scan found zero dangerouslySetInnerHTML/eval sinks in client/src. |  |
| MF-SEC-021 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | NoSQL operator in login -> 500, in search -> 404 | DEF-015 |
| MF-SEC-022 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | 20 rapid failed logins -> 0 throttled (RateLimit-Limit=10000 per 15m across /api; no strict login limiter) | DEF-019 |
| MF-SEC-023 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Headers present: ['Content-Security-Policy', 'Cross-Origin-Opener-Policy', 'Cross-Origin-Resource-Policy', 'Referrer-Policy', 'Strict-Transport-Security', 'X-Content-Type-Options', 'X-DNS-Prefetch-Control', 'X-Downloa... |  |
| MF-SEC-024 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | CORS allows origin='*' (Access-Control-Allow-Origin=*) even for unapproved origin https://evil-origin.example | DEF-018 |
| MF-SEC-025 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | No server-side logout/token revocation (/api/auth/logout -> 404); existing JWT remains valid on /api/auth/me -> 200 | DEF-020 |
| MF-SEC-026 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Audit log contains REFUND_APPROVED=True |  |
| MF-NEG-001 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Missing fields register -> 400 |  |
| MF-NEG-002 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Invalid email 'not-an-email' register -> 201: None | DEF-022 |
| MF-NEG-003 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Duplicate email uppercase -> 400 |  |
| MF-NEG-004 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | 2-char password '12' register -> 201 (accepted without min password check) | DEF-022 |
| MF-NEG-005 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Empty login -> 400 |  |
| MF-NEG-006 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Leading/trailing space email login -> 200: logged in |  |
| MF-NEG-007 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | 50,000-char fullName accepted=True (status 200) | DEF-022 |
| MF-NEG-008 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Missing campaign fields -> 400 |  |
| MF-NEG-009 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Negative fundingGoal -> 400 |  |
| MF-NEG-010 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Zero fundingGoal -> 400 |  |
| MF-NEG-011 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Non-numeric fundingGoal -> 400 |  |
| MF-NEG-012 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Excessively large fundingGoal 1e18 -> 201 | DEF-023 |
| MF-NEG-013 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Invalid category/urgency enum -> 400 |  |
| MF-NEG-014 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Duplicate submission with clientCampaignId -> 201/200, same_id=True |  |
| MF-NEG-015 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Nonexistent campaign ID -> 404 |  |
| MF-NEG-016 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Hospital review on completed campaign allowed (200, status became rejected) | DEF-013 |
| MF-NEG-017 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Invalid campaign status value -> 400 |  |
| MF-NEG-018 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Missing campaignId -> 400 |  |
| MF-NEG-019 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Missing amount -> 400 |  |
| MF-NEG-020 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Zero/negative amount -> 400/400 |  |
| MF-NEG-021 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Amount > 5000000 -> 400 |  |
| MF-NEG-022 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Donate to suspended campaign -> 404 |  |
| MF-NEG-023 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Unknown orderId in verify-payment -> 200: {'success': True, 'verified': True, 'message': 'Payment verified and donation recorded successfully.', 'donation': {'donorId': '6b1c21152a6c1c638d2d555a', 'donorName': 'Synthe... | DEF-005 |
| MF-NEG-024 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Mismatched amount in verify-payment -> 200 (campaign raisedAmount updated=100499) | DEF-006 |
| MF-NEG-025 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Replay verification idempotent=True |  |
| MF-NEG-026 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Malformed receipt ID -> 404 |  |
| MF-NEG-027 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Refund for unrelated donor's donation -> 403 |  |
| MF-NEG-028 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Duplicate pending refund request -> 201 (allowed second pending refund!) | DEF-014 |
| MF-NEG-029 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Empty milestone / invalid stage -> 400 |  |
| MF-NEG-030 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Invalid dischargeDate -> 400 |  |
| MF-NEG-031 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Negative NGO allocation -> 400 |  |
| MF-NEG-032 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Allocation > available balance -> 201 (allowed overdraft!) | DEF-010 |
| MF-NEG-033 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Allocation to rejected campaign -> 201 | DEF-012 |
| MF-NEG-034 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Transfer to same NGO -> 201 | DEF-011 |
| MF-NEG-035 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Transfer > pool -> 201 | DEF-011 |
| MF-NEG-036 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Transfer to nonexistent NGO -> 201 | DEF-011 |
| MF-NEG-037 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Nonexistent user toggle-status -> 404 |  |
| MF-NEG-038 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Unsupported type 'bogustype' with valid NGO ID -> 200, invalid status 'bogusstatus' -> 400 | DEF-025 |
| MF-NEG-039 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Regex special chars in search -> 500 | DEF-016 |
| MF-NEG-040 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Pagination boundary page=0 -> 500, page=-1&limit=0 -> 200 | DEF-017 |
| MF-NEG-041 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | 0-byte empty.pdf upload -> 200 | DEF-024 |
| MF-NEG-042 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Oversized upload -> 400 |  |
| MF-NEG-043 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Spoofed .pdf with text/plain shell script -> 200 (only checks extension!) | DEF-024 |
| MF-NEG-044 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Started server with unreachable MONGODB_URI (127.0.0.1:27099); logged '[Database Error] connect ECONNREFUSED' and exited cleanly with code 1 without stack trace. |  |
| MF-NEG-045 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser timeout UI check blocked (Chrome remote debugging DevToolsActivePort not active). |  |
| MF-NEG-046 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | 5 concurrent 100-INR allocations -> campaign raised=200 (expected 500), NGO allocated delta=200 (expected 500) | DEF-007 |
| MF-NEG-047 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser empty dashboard UI check blocked (Chrome remote debugging DevToolsActivePort not active). |  |
| MF-NEG-048 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser nested route refresh check blocked (Chrome remote debugging DevToolsActivePort not active). |  |
| MF-REG-001 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | API login/register/me checks pass (MF-API-002, MF-API-004, MF-API-008); UI logout/revocation defect tracked under MF-SEC-025. |  |
| MF-REG-002 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser role routing check blocked (Chrome remote debugging DevToolsActivePort not active). |  |
| MF-REG-003 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | API authorization checks fail on unauthenticated /api/documents/upload (MF-SEC-018), /uploads static files (MF-SEC-019), and unauthenticated /api/donations/receipt/:id (MF-SEC-008); admin/hospital/NGO RBAC passes. | DEF-002 |
| MF-REG-004 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | API campaign create/approve/list/detail executes, but patient-created campaigns auto-approve without review (MF-SEC-010). | DEF-001 |
| MF-REG-005 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | API verify-payment works and replays idempotently, but mismatched amount/unknown order verification succeeds without order integrity check (MF-NEG-023, MF-NEG-024). | DEF-005 |
| MF-REG-006 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Authenticated receipt retrieval returns matching donation amount and receiptNumber (MF-API-021); anonymous access issue tracked under MF-SEC-008. |  |
| MF-REG-007 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Refund submit and admin review persist and log audit entries (MF-API-023, MF-API-037), but duplicate pending refunds are allowed (MF-NEG-028). | DEF-014 |
| MF-REG-008 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | NGO allocation/transfer endpoints succeed sequentially (MF-API-031, MF-API-032), but lack balance/target/concurrency guards (MF-NEG-032..036, MF-NEG-046) and UI CaseTransfersPage dropdown lacks otherNgos from API. | DEF-007 |
| MF-REG-009 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Audit logs capture user auth, campaign creation, hospital review, donations, refunds, user toggles, and org verification (MF-API-038, MF-SEC-026). |  |
| MF-REG-010 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser refresh persistence check blocked (Chrome remote debugging DevToolsActivePort not active). |  |
| MF-REG-011 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-012 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-013 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-014 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-015 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-016 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-017 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-018 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-019 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-020 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-021 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-022 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-023 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Frontend production build (`npm run build` in client/) succeeded in 3.34s producing dist/. |  |
| MF-REG-024 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | Server started on 5055 and health returned 200 |  |
| MF-REG-025 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | BLOCKED | Live browser UI execution blocked: Chrome remote debugging DevToolsActivePort not active on host (backend/Vite servers verified running). |  |
| MF-REG-026 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | Campaign raisedAmount vs completed Donation sum mismatches: [{'title': 'Emergency Open-Heart Mitral Valve Surgery for Father of Two', 'raised': 650000, 'donSum': 30000}, {'title': 'Help 5-Year-Old Emma Beat Acute Lymp... | DEF-008 |
| MF-REG-027 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | FAIL | NGO allocatedFunds vs FundAllocation records: [{'name': 'Global Hope Healthcare Foundation', 'pool': 175000, 'allocated': 100059799, 'allocSum': 100016499}, {'name': 'Little Hearts Pediatric Relief Fund', 'pool': 1200... | DEF-009 |
| MF-REG-028 | c5f5b01 | 2026-12-11 | Antigravity QA Agent | PASS | verify-payment replay idempotent=True, campaign clientCampaignId idempotent=True |  |

## Summary
- Total test cases: 194
- Passed: 86
- Failed: 36
- Blocked: 68
- Not implemented: 4
- Not run: 0
- Critical/high defects open: 15 (P0/P1 defects `DEF-001`–`DEF-015`, plus 13 additional Medium/Low/UI defects `DEF-016`–`DEF-028`; see `09_BUG_REPORTS.md`)
- Overall recommendation: **DO NOT RELEASE TO PRODUCTION** until P0/P1 security, authorization, payment verification, upload access, and financial integrity defects are resolved, and live browser UI regression is completed with Chrome remote debugging enabled.
