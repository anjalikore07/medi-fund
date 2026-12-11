# MediFund (MFMS) — Testing Documentation

## Purpose
This pack provides a source-aware test plan for the MediFund / HealFund MERN application. It covers the features documented in the repository README and asks the tester to verify each feature against the implementation before execution.

## Important instructions
- Treat the repository source code as the final authority. The README may describe intended features that are incomplete, simulated, or not wired to the UI.
- Before testing, inspect `client/`, `server/`, route files, controllers, models, middleware, package scripts, and environment configuration.
- Mark each case **PASS**, **FAIL**, **BLOCKED**, or **NOT IMPLEMENTED**. Do not mark a case PASS without executing it and recording evidence.
- Use a local/test database and synthetic patient information only. Never use real medical records, real payment credentials, or real personal information.
- The payment sandbox is described as simulated. Do not attempt real transactions.
- Do not expose secrets, JWTs, passwords, or uploaded medical documents in screenshots or reports.

## Document index
- `01_TEST_PLAN.md` — scope, approach, environment, entry/exit criteria.
- `02_FUNCTIONAL_TEST_CASES.md` — end-to-end UI and workflow tests.
- `03_API_TEST_CASES.md` — API endpoint tests.
- `04_SECURITY_ROLE_TEST_CASES.md` — authentication, authorization, role boundaries, upload safety.
- `05_VALIDATION_NEGATIVE_TEST_CASES.md` — invalid inputs, boundary conditions, failures.
- `06_REGRESSION_COMPATIBILITY_TEST_CASES.md` — regression, usability, responsive and browser checks.
- `07_TEST_DATA_AND_EXECUTION_LOG.md` — safe sample data and execution recording.
- `08_BUG_REPORT_TEMPLATE.md` — defect reporting template.

## Documented feature areas
The README describes patient, donor, hospital, NGO, and admin roles; campaign creation and review; donation/payment simulation and receipts; treatment updates; NGO allocations and case transfers; refunds; user and organization administration; notifications; audit logs; and dashboards/analytics. Confirm each exists in the current source before testing.

## Local setup (confirm against package scripts)
The README documents Node.js 18+ or 20+, MongoDB local/Atlas, backend on port 5000, and Vite frontend on port 5173. It documents:
```bash
cd server
npm install
npm run seed
npm start
```
In a second terminal:
```bash
cd client
npm install
npm run dev
```
Open `http://localhost:5173`. Health endpoint documented as `GET http://localhost:5000/api/health`.

Do not assume `.env` values shown in README are safe for production. Use local-only test secrets and keep `.env` out of Git.
