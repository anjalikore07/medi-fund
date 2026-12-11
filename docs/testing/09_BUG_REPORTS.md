# 09 — Defect / Bug Reports

Generated from execution on commit `c5f5b01` (`2026-12-11`, Windows, Node `v24.18.0`, npm `11.16.0`, MongoDB `127.0.0.1:27017/medifund_test`).

---

## DEF-001 — Patient-created campaigns auto-approve and self-mark verified
- **Defect ID:** DEF-001
- **Title:** Patient campaign creation hardcodes `status: 'approved'` and `verifiedByHospital: true`
- **Related test case ID:** `MF-SEC-010`, `MF-REG-004`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Patient (and unauthenticated fallback)
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
`POST /api/campaigns` sets `status: 'approved'`, `verifiedByHospital: true`, `verifiedByNgo: true`, and marks all `medicalDocuments` as `verified: true` upon creation, bypassing hospital and admin review. `PUT /api/campaigns/:id` also allows a patient updating `medicalDocuments` to reset status to `approved`.

### Preconditions
Authenticated patient account (`POST /api/auth/register` or `login`).

### Steps to reproduce
1. Authenticate as a `patient` user.
2. Send `POST /api/campaigns` with valid synthetic campaign payload (including `status: "rejected"`, `verifiedByHospital: true`).
3. Inspect response JSON.

### Expected result
New patient campaign starts in `pending_hospital` (or `draft`) with `verifiedByHospital: false`, and any privileged status/verification fields in the request are ignored or rejected.

### Actual result
Server returned `201 Created` with `status: "approved"`, `verifiedByHospital: true`, `verifiedByNgo: true`. (See `server/src/controllers/campaignController.js` lines 280–284 and 363–365.)

### Frequency
Always

### Impact
Any patient (or unauthenticated caller via `optionalAuth` on `POST /api/campaigns`) can publish unverified public fundraising campaigns immediately without hospital or admin approval.

---

## DEF-002 — Unauthenticated medical document upload and patient fallback
- **Defect ID:** DEF-002
- **Title:** `POST /api/documents/upload` and `patientRoutes` allow unauthenticated uploads and fall back to latest patient record
- **Related test case ID:** `MF-SEC-018`, `MF-REG-003`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous (no `Authorization` header)
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
`documentRoutes.js` and `patientRoutes.js` attach `optionalAuth` instead of `protect`. When `req.user` is absent, `documentController.js` and `patientController.js` fall back to `Patient.findOne().sort({ createdAt: -1 })` and attach uploaded files/UPI/QR data to an unrelated patient's profile and campaigns.

### Steps to reproduce
1. Send `POST /api/documents/upload` with a synthetic PDF without an `Authorization` header.

### Expected result
`401 Unauthorized` denying unauthenticated document uploads.

### Actual result
Returned `200 OK`, stored the file on disk, and attached it to the most recently created patient profile (`server/src/routes/documentRoutes.js` line 37, `server/src/controllers/documentController.js` lines 41–43).

### Frequency
Always

### Impact
Unauthorized attackers can upload arbitrary files and tamper with another patient's documents, QR code, and UPI ID.

---

## DEF-003 — Uploaded medical documents publicly exposed under `/uploads` without auth
- **Defect ID:** DEF-003
- **Title:** Static `/uploads` route serves patient medical documents to unauthenticated callers
- **Related test case ID:** `MF-SEC-019`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
`server/src/server.js` line 77 mounts `app.use('/uploads', express.static(...))` with no authentication or authorization check.

### Steps to reproduce
1. Upload a synthetic PDF via `POST /api/documents/upload` and capture returned `url` (`/uploads/file-...pdf`).
2. Send unauthenticated `GET /uploads/file-...pdf`.

### Expected result
Access denied (`401`/`403`) or signed/authorized download restricted to permitted roles.

### Actual result
Returned `200 OK` with full file contents to an unauthenticated request.

### Frequency
Always

### Impact
All uploaded medical reports, prescriptions, identity proofs, and QR images are publicly accessible if their filenames are known or guessed.

---

## DEF-004 — Unauthenticated access permitted on `GET /api/donations/receipt/:id`
- **Defect ID:** DEF-004
- **Title:** Receipt endpoint permits anonymous access when no JWT is sent
- **Related test case ID:** `MF-SEC-008`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous
- **Severity:** High
- **Priority:** P0
- **Status:** New

### Description
`donationRoutes.js` line 40 uses `optionalAuth`, and `donationController.js` line 952 only checks ownership when `req.user` is truthy (`if (donation.donorId && req.user && ...)`).

### Steps to reproduce
1. Complete a donation as an authenticated donor.
2. Call `GET /api/donations/receipt/<donationId>` without an `Authorization` header.

### Expected result
`401`/`403` when requesting another user's private donation receipt without authentication.

### Actual result
Authenticated other donor received `403`, but an unauthenticated caller received `200 OK` with donor name, donor email, transaction ID, and receipt details.

### Frequency
Always

### Impact
Donor PII (name, email, donation amount, transaction ID) is exposed to unauthenticated callers who possess or enumerate a donation ID.

---

## DEF-005 — `verify-payment` accepts unknown/nonexistent `razorpay_order_id`
- **Defect ID:** DEF-005
- **Title:** `POST /api/donations/verify-payment` creates a completed donation even when `orderId` does not exist
- **Related test case ID:** `MF-NEG-023`, `MF-REG-005`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Donor / Anonymous (`optionalAuth`)
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
In `donationController.js` lines 666–720, when no matching pending `Donation` is found for `donationId` or `orderId`, the controller falls into an `else` branch that creates a brand-new `completed` donation and increments `campaign.raisedAmount`, skipping HMAC signature validation whenever `keySecret` contains `'secure_2026'` (line 654).

### Steps to reproduce
1. Call `POST /api/donations/verify-payment` with `razorpay_order_id: "order_nonexistent_999"`, `razorpay_payment_id: "pay_nonexistent_999"`, valid `campaignId`, and `amount: 500`.

### Expected result
`400`/`404` rejecting unknown order IDs and invalid/missing payment signatures.

### Actual result
Returned `200 OK`, created a `completed` donation record, and incremented `campaign.raisedAmount` by 500.

### Frequency
Always

### Impact
Anyone can forge completed donations and inflate campaign raised totals without creating or paying an order.

---

## DEF-006 — `verify-payment` trusts client-supplied `amount` over stored order amount
- **Defect ID:** DEF-006
- **Title:** Payment verification overwrites/credits client-supplied `amount` that differs from created order
- **Related test case ID:** `MF-NEG-024`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Donor
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
`donationController.js` line 674 computes `const donationAmount = Number(amount || donation?.amount || 500);` and adds `donationAmount` to `campaign.raisedAmount` (line 723) without validating that `amount` matches `donation.amount`, and without updating `donation.amount` consistently (so `donation.amount` stays 500 while `campaign.raisedAmount` increases by 99,999).

### Steps to reproduce
1. Create an order for `500` INR via `POST /api/donations/create-order`.
2. Call `POST /api/donations/verify-payment` with that `orderId`/`donationId` and `amount: 99999`.

### Expected result
`400` rejecting the mismatched amount.

### Actual result
Returned `200 OK` and incremented `campaign.raisedAmount` by `99999` while the Donation document kept `amount: 500`, causing immediate financial mismatch (`MF-REG-026`).

### Frequency
Always

### Impact
Corrupts campaign raised totals vs donation ledger totals.

---

## DEF-007 — Concurrent NGO allocations suffer lost updates (non-atomic read-modify-write)
- **Defect ID:** DEF-007
- **Title:** Concurrent `POST /api/ngos/allocations` requests lose updates on `campaign.raisedAmount` and `ngo.allocatedFunds`
- **Related test case ID:** `MF-NEG-046`, `MF-REG-008`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** NGO
- **Severity:** Critical
- **Priority:** P0
- **Status:** New

### Description
`ngoController.js` lines 349–361 (`donateToCampaign`) reads `campaign` and `ngo`, adds `parsedAmount` in JS memory, and calls `.save()` instead of atomic `$inc` / conditional `$expr` updates.

### Steps to reproduce
1. Dispatch 5 concurrent `POST /api/ngos/allocations` requests of `100` INR each for the same campaign and NGO.

### Expected result
`campaign.raisedAmount` increases by `500` and `ngo.allocatedFunds` increases by `500`.

### Actual result
All 5 requests returned `201 Created` (5 `Donation` and 5 `FundAllocation` docs created totaling `500`), but `campaign.raisedAmount` became `200` and `ngo.allocatedFunds` increased by only `200` (300 INR lost in aggregate totals).

### Frequency
Always under concurrency

### Impact
Financial totals on both campaigns and NGO pools become inaccurate under concurrent requests.

---

## DEF-008 — Campaign `raisedAmount` does not match completed `Donation` sum
- **Defect ID:** DEF-008
- **Title:** Seeded and post-mutation `Campaign.raisedAmount` diverges from completed `Donation` sums
- **Related test case ID:** `MF-REG-026`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** System / Database
- **Severity:** High
- **Priority:** P0
- **Status:** New

### Description
`seedData.js` initializes campaigns with large `raisedAmount` values (`650000`, `840000`, `480000`, `720000`, `1500000`) without matching `Donation` documents (`30000`, `10000`, `0`, `0`, `0`), and `DEF-006`/`DEF-007` introduce further runtime divergence.

### Expected result
`Campaign.raisedAmount` equals the sum of verified/completed donations per business rule.

### Actual result
Observed 7 mismatched campaigns in `medifund_test` (e.g., `650000` vs `30000`; `480000` vs `0`; `Conc Camp` `200` vs `400`).

### Frequency
Always

---

## DEF-009 — NGO `allocatedFunds` does not match `FundAllocation` ledger
- **Defect ID:** DEF-009
- **Title:** Seeded and newly registered NGO `allocatedFunds` lacks backing `FundAllocation` records
- **Related test case ID:** `MF-REG-027`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** NGO / System
- **Severity:** High
- **Priority:** P1
- **Status:** New

### Description
`authController.js` line 99 initializes newly registered NGOs with `totalFundPool: 150000, allocatedFunds: 35000` (with 0 `FundAllocation` rows), and `seedData.js` sets `48500` / `42000` without matching `FundAllocation` records. Combined with `DEF-007`, `allocatedFunds` does not reconcile with allocations.

### Expected result
NGO balance equals opening pool minus recorded allocations/disbursements.

### Actual result
`Global Hope Healthcare Foundation` (`allocated: 100059799`, `allocSum: 100016499`), `Little Hearts` (`allocated: 42000`, `allocSum: 0`), `Second Relief Trust` (`allocated: 35000`, `allocSum: 0`).

### Frequency
Always

---

## DEF-010 — NGO allocation allows overdraft beyond available fund pool
- **Defect ID:** DEF-010
- **Title:** `POST /api/ngos/allocations` permits allocating amounts exceeding `totalFundPool - allocatedFunds`
- **Related test case ID:** `MF-NEG-032`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** NGO
- **Severity:** High
- **Priority:** P0
- **Status:** New

### Description
`ngoController.js` (`donateToCampaign`) never checks `ngo.totalFundPool - ngo.allocatedFunds >= parsedAmount`.

### Steps to reproduce
1. Call `POST /api/ngos/allocations` as NGO with `amount: 99999999`.

### Expected result
`400` rejecting allocation exceeding available pool balance.

### Actual result
Returned `201 Created`, driving `ngo.allocatedFunds` above `100,000,000` against a `175,000` pool.

### Frequency
Always

---

## DEF-011 — NGO `transfer-case` lacks validation on destination NGO, self-transfer, and pool limit
- **Defect ID:** DEF-011
- **Title:** `POST /api/ngos/transfer-case` accepts self-transfers, nonexistent target NGOs, and amounts exceeding pool
- **Related test case ID:** `MF-NEG-034`, `MF-NEG-035`, `MF-NEG-036`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** NGO
- **Severity:** High
- **Priority:** P1
- **Status:** New

### Description
`ngoController.js` lines 603–626 (`transferCase`) writes directly to `CaseTransfer.create` without verifying `toNgoId !== ngo._id`, checking that `toNgoId` exists in `NGO`, or validating `amountNeeded` against pool limits.

### Expected result
`400`/`404` rejecting self-transfer, invalid destination NGO, and excessive amount.

### Actual result
All three invalid transfer requests returned `201 Created`.

### Frequency
Always

---

## DEF-012 — NGO allocation allowed on rejected/ineligible campaigns
- **Defect ID:** DEF-012
- **Title:** `POST /api/ngos/allocations` accepts rejected campaigns
- **Related test case ID:** `MF-NEG-033`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** NGO
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
`donateToCampaign` only checks `if (!campaign)` and does not check `campaign.status` or `verifiedByHospital`.

### Actual result
Allocating `100` to a `rejected` campaign returned `201 Created`.

### Frequency
Always

---

## DEF-013 — Hospital review can overwrite an already `completed` campaign to `rejected`
- **Defect ID:** DEF-013
- **Title:** `PUT /api/campaigns/:id/hospital-review` permits state transition on finalized `completed` campaigns
- **Related test case ID:** `MF-NEG-016`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Hospital
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
`campaignController.js` (`hospitalReview`, lines 387–437) does not guard against finalized states (`completed`, `rejected`, `suspended`).

### Actual result
Calling `PUT /api/campaigns/:id/hospital-review` with `action: "reject"` on a `completed` campaign returned `200 OK` and changed its status to `rejected`.

### Frequency
Always

---

## DEF-014 — Duplicate pending refund requests allowed for the same donation
- **Defect ID:** DEF-014
- **Title:** `POST /api/donations/refund-request` allows creating multiple pending refund requests for one donation
- **Related test case ID:** `MF-NEG-028`, `MF-REG-007`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Donor
- **Severity:** High
- **Priority:** P1
- **Status:** New

### Description
`donationController.js` (`requestRefund`, lines 983–1012) does not check if an existing `pending` or `approved` `RefundRequest` already exists for `donationId` (or if `donation.transactionStatus === 'refunded'`). Approving multiple refund requests would deduct `raisedAmount` multiple times.

### Actual result
Second `POST /api/donations/refund-request` for the same `donationId` returned `201 Created`.

### Frequency
Always

---

## DEF-015 — NoSQL operator injection in login/search causes unhandled 500/404 errors
- **Defect ID:** DEF-015
- **Title:** MongoDB operator objects (`$gt`, `$ne`) in JSON body/query reach Mongoose unvalidated
- **Related test case ID:** `MF-SEC-021`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous
- **Severity:** High
- **Priority:** P0
- **Status:** New

### Description
`POST /api/auth/login` with `{"email": {"$gt": ""}, "password": {"$gt": ""}}` calls `email.toLowerCase()` throwing a `TypeError` (`500 Internal Server Error`) instead of controlled `400` input validation. `GET /api/campaigns?search[$ne]=foo&category[$gt]=` returned `404` / cast behavior instead of `400` type validation.

### Expected result
Controlled `400 Bad Request` rejecting non-string `email`, `password`, and filter parameters.

### Actual result
`POST /api/auth/login` returned `500`; `GET /api/campaigns` with object query params returned `404`.

### Frequency
Always

---

## DEF-016 — Unescaped RegExp special characters in campaign `search` cause HTTP 500
- **Defect ID:** DEF-016
- **Title:** `GET /api/campaigns?search=...` passes raw user input to `$regex`, crashing query with 500 on regex metacharacters
- **Related test case ID:** `MF-NEG-039`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Public
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`campaignController.js` lines 60–65 pass `search` directly into `{ $regex: search, $options: 'i' }` without escaping RegExp metacharacters.

### Steps to reproduce
1. Request `GET /api/campaigns?search=.*%2B%3F%5E%24%7B%7D()%7C%5B%5D%5C`.

### Expected result
`200` with safely escaped literal search (or controlled `400`).

### Actual result
`500 Internal Server Error` (`Regular expression is invalid`).

### Frequency
Always

---

## DEF-017 — Pagination boundary `page=0` causes HTTP 500 (`skip(-9)`)
- **Defect ID:** DEF-017
- **Title:** `GET /api/campaigns?page=0` passes negative skip to Mongoose resulting in HTTP 500
- **Related test case ID:** `MF-NEG-040`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Public
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`campaignController.js` lines 79–81 compute `skip = (pageNum - 1) * limitNum` without clamping `pageNum >= 1` and `limitNum >= 1`.

### Actual result
`GET /api/campaigns?page=0&limit=5` returned `500`; `page=-1&limit=0` returned `200` with `totalPages: null` (JSON serialization of `Infinity`).

### Frequency
Always

---

## DEF-018 — Wildcard CORS configuration (`origin: '*'`, `credentials: true`)
- **Defect ID:** DEF-018
- **Title:** Server CORS allows `Access-Control-Allow-Origin: *` for any arbitrary origin
- **Related test case ID:** `MF-SEC-024`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous / Cross-origin
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
`server/src/server.js` line 46 sets `cors({ origin: '*', credentials: true, ... })` instead of restricting to `process.env.CLIENT_URL`.

### Actual result
`OPTIONS /api/health` with `Origin: https://evil-origin.example` returned `Access-Control-Allow-Origin: *`.

### Frequency
Always

---

## DEF-019 — No effective rate limiting on `/api/auth/login`
- **Defect ID:** DEF-019
- **Title:** Login endpoint shares global `10000` requests/15m limit with no brute-force throttling
- **Related test case ID:** `MF-SEC-022`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Anonymous
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
`server/src/server.js` lines 64–74 configures a single `apiLimiter` of `max: 10000` per 15 minutes across `/api`, and no tighter auth rate limiter on `/api/auth/login`.

### Actual result
20 consecutive failed login attempts all returned `401` with `RateLimit-Limit: 10000` and `0` throttled (`429`).

### Frequency
Always

---

## DEF-020 — Stateless JWT has no logout/revocation mechanism
- **Defect ID:** DEF-020
- **Title:** No server-side logout or token revocation; tokens remain valid after client logout
- **Related test case ID:** `MF-SEC-025`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Authenticated user
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`authRoutes.js` has no `/logout` endpoint and `auth.js` (`protect`) performs no token blacklist/version check.

### Actual result
`POST /api/auth/logout` returned `404`; previously issued JWT continued returning `200 OK` on `GET /api/auth/me`.

### Frequency
Always

---

## DEF-021 — Hardcoded fallback JWT & Razorpay secrets in backend source
- **Defect ID:** DEF-021
- **Title:** Hardcoded fallback `JWT_SECRET` and `RAZORPAY_KEY_SECRET` strings present in source
- **Related test case ID:** `MF-SEC-014`
- **Build/commit:** `c5f5b01`
- **Environment:** Repository source
- **Role/account type:** System
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
`server/src/middleware/auth.js`, `campaignRoutes.js`, `patientRoutes.js`, `documentRoutes.js`, `authController.js`, and `donationController.js` contain hardcoded fallback strings (`'medifund_super_secret_jwt_key_2026_secure'` and `'secret_medifund_key_secure_2026'`) instead of failing fast when secrets are missing in production. (Note: no `.env` is tracked in Git and no secrets were found in `client/dist/`.)

### Frequency
Always

---

## DEF-022 — Missing email format, password length, and string length validation on User/Profile
- **Defect ID:** DEF-022
- **Title:** Registration accepts invalid emails (`"not-an-email"`) and 2-char passwords; profile accepts 50,000-char names
- **Related test case ID:** `MF-NEG-002`, `MF-NEG-004`, `MF-NEG-007`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Public / Authenticated user
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`User.js` and `authController.js` do not validate email regex, minimum password length, or maximum `fullName` length.

### Actual result
- `POST /api/auth/register` with `email: "not-an-email"` returned `201 Created`.
- `POST /api/auth/register` with `password: "12"` returned `201 Created`.
- `PUT /api/auth/profile` with 50,000-char `fullName` returned `200 OK`.

### Frequency
Always

---

## DEF-023 — No upper-bound validation on Campaign `fundingGoal`
- **Defect ID:** DEF-023
- **Title:** `POST /api/campaigns` accepts astronomically large `fundingGoal` (`1e18`)
- **Related test case ID:** `MF-NEG-012`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Patient
- **Severity:** Low
- **Priority:** P2
- **Status:** New

### Description
`campaignController.js` line 194 checks `parsedFundingGoal < 100` but enforces no upper bound. `fundingGoal: 1e18` returned `201 Created`.

### Frequency
Always

---

## DEF-024 — Upload validation returns HTTP 500 for disallowed extensions and accepts 0-byte / spoofed files
- **Defect ID:** DEF-024
- **Title:** Multer `fileFilter` throws 500 instead of 400; 0-byte and spoofed `.pdf` text payloads are accepted
- **Related test case ID:** `MF-SEC-015`, `MF-NEG-041`, `MF-NEG-043`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Patient
- **Severity:** Medium
- **Priority:** P1
- **Status:** New

### Description
In `server/src/middleware/upload.js`, `fileFilter` checks only `path.extname(file.originalname)` and passes a generic `Error` (resulting in HTTP `500` from `errorHandler.js`), while failing to reject `0`-byte files or check MIME/magic bytes.

### Actual result
- `.exe` upload → `500` (expected controlled `400`).
- `0`-byte `empty.pdf` → `200 OK`.
- `spoof.pdf` containing `#!/bin/sh` (`text/plain`) → `200 OK`.

### Frequency
Always

---

## DEF-025 — `PUT /api/admin/organizations/:type/:id` ignores unsupported `:type`
- **Defect ID:** DEF-025
- **Title:** Organization accreditation endpoint treats any non-`hospital` `:type` as `NGO`
- **Related test case ID:** `MF-NEG-038`
- **Build/commit:** `c5f5b01`
- **Environment:** Windows, Node `v24.18.0`, MongoDB `medifund_test`
- **Role/account type:** Admin
- **Severity:** Low
- **Priority:** P2
- **Status:** New

### Description
`adminController.js` lines 258–260 branch `if (type === 'hospital') ... else { ... NGO ... }` without validating `type === 'ngo'`. Calling `PUT /api/admin/organizations/bogustype/<ngoId>` with `status: "verified"` returned `200 OK` and mutated the NGO.

### Frequency
Always

---

## DEF-026 — `CaseTransfersPage` destination NGO dropdown always empty (`otherNgos` missing from API)
- **Defect ID:** DEF-026
- **Title:** `CaseTransfersPage` reads `data.otherNgos`, which `/api/ngos/dashboard` does not return
- **Related test case ID:** `MF-F-041`
- **Build/commit:** `c5f5b01`
- **Environment:** Frontend source (`client/src/pages/ngo/NgoPages.jsx` & `server/src/controllers/ngoController.js`)
- **Role/account type:** NGO
- **Severity:** High
- **Priority:** P1
- **Status:** New

### Description
`client/src/pages/ngo/NgoPages.jsx` lines 91–92 populate the destination partner NGO dropdown from `data.otherNgos || []`, whereas `server/src/controllers/ngoController.js` lines 185–214 return `leaderboard: allNgos` and never include an `otherNgos` property.

### Expected result
Destination NGO `<select>` lists partner NGOs so an NGO can submit a case transfer from the UI.

### Actual result
`otherNgos` is `undefined`, leaving `toNgoId` empty and preventing UI transfer submission (`Select campaign and destination partner NGO`).

### Frequency
Always

---

## DEF-027 — `CampaignDetailPage` reads wrong response key for campaign donor list
- **Defect ID:** DEF-027
- **Title:** `CampaignDetailPage` reads `donorsRes.data.donors` instead of `donorsRes.data.donations`
- **Related test case ID:** `MF-F-009`
- **Build/commit:** `c5f5b01`
- **Environment:** Frontend source (`client/src/pages/public/CampaignDetailPage.jsx` & `server/src/controllers/donationController.js`)
- **Role/account type:** Public / Donor
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`CampaignDetailPage.jsx` line 50 executes `setDonors(donorsRes.data.donors || [])`, but `GET /api/donations/campaign/:campaignId` (`donationController.js` line 914) returns `{ success: true, donations }`. Persisted donations do not load in the campaign Donors tab.

### Frequency
Always

---

## DEF-028 — Admin sidebar omits links to Refunds, Audit Logs, Campaign Management, and Reports
- **Defect ID:** DEF-028
- **Title:** `DashboardLayout.jsx` admin navigation omits routes wired in `App.jsx`
- **Related test case ID:** `MF-F-035`, `MF-F-047`
- **Build/commit:** `c5f5b01`
- **Environment:** Frontend source (`client/src/components/layout/DashboardLayout.jsx` & `client/src/App.jsx`)
- **Role/account type:** Admin
- **Severity:** Medium
- **Priority:** P2
- **Status:** New

### Description
`App.jsx` defines `/admin/campaigns`, `/admin/refunds`, `/admin/audit-logs`, and `/admin/reports`, but `DashboardLayout.jsx` lines 68–73 only render sidebar links for `/admin/dashboard`, `/admin/users`, and `/admin/organizations`, making refund review and audit logs unreachable via the sidebar UI.

### Frequency
Always
