# 01 — Test Plan

## 1. Objective
Verify that MediFund behaves correctly for each implemented role and workflow, that APIs enforce validation and access control, and that data remains consistent across the UI, API, and database.

## 2. Scope
### In scope
- Registration, login, demo login, current-user profile, profile update.
- Public campaign browsing, search/filter/sort/pagination, campaign details.
- Patient campaign submission and medical-document upload, if implemented.
- Hospital verification/review and clinical estimate updates.
- Admin campaign approval/suspension.
- Donation order creation, simulated payment verification, donation history, receipt retrieval, refund requests and review.
- Treatment/recovery updates and timeline.
- NGO directory/dashboard, fund allocations, inter-NGO case transfers.
- Admin dashboard, user activation/deactivation, organization accreditation, audit logs.
- Notifications, error handling, responsive layout, security and role boundaries.

### Out of scope unless explicitly implemented
- Real payment processing, actual bank transfers, actual tax/legal certification, external identity verification, production clinical validation, and any claim that a generated receipt is legally tax-deductible. Verify wording and disclaimers in the product.

## 3. Test levels
- Static review: route definitions, schemas, validation, middleware, secrets/configuration.
- Unit: utility functions, validators, business rules.
- API integration: endpoint status, response schema, persistence, authorization.
- UI functional: workflows through browser.
- End-to-end: cross-role workflows.
- Regression: re-run critical flows after fixes.
- Security: access control, input handling, upload restrictions, rate limiting, headers, secret exposure.

## 4. Roles and permissions
Validate actual permissions from server middleware/controllers, not just hidden UI buttons:
- Patient: own profile/campaigns and relevant progress.
- Donor: browse campaigns, donate, view own donation history/receipts, request refunds.
- Hospital: review assigned/eligible patient claims and publish treatment updates where authorized.
- NGO: view own pool and make permitted allocations/transfers.
- Admin: governance actions, approvals, user/organization management, refunds, audit logs.

## 5. Environment
- Dedicated local test database, resettable seed data.
- Backend and frontend versions recorded.
- Node and npm versions recorded.
- Browser/version recorded.
- Environment variables loaded from local ignored `.env`.
- No production database or real user data.

## 6. Entry criteria
- Dependencies install successfully.
- Application starts without fatal errors.
- Database connection succeeds.
- Seed script completes or test fixtures are prepared.
- Test accounts for each implemented role are available.
- API base URL and frontend URL are confirmed.
- Source review identifies actual routes and feature gaps.

## 7. Exit criteria
- All critical/high-priority implemented-feature cases executed.
- No unresolved critical security or data-integrity defects.
- Failed/blocked/not-implemented cases documented.
- Regression suite completed after fixes.
- Test report includes evidence and environment details.

## 8. Priority
- P0: authentication bypass, cross-role privilege escalation, unauthorized access to medical documents, incorrect financial totals.
- P1: campaign approval, donation verification, duplicate payment processing, incorrect allocation/refund.
- P2: filters, pagination, profile updates, dashboard metrics, notifications.
- P3: cosmetic layout and minor usability issues.

## 9. Required evidence
For each case record: execution date, build/commit, role, test data ID, steps, expected result, actual result, status, screenshot/log reference, and defect ID. Redact tokens, passwords, personal/medical details, and secrets.
