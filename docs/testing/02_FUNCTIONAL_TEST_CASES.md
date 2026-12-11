# 02 — Functional Test Cases

**Execution rule:** Run only when the feature exists in source. If absent, mark `NOT IMPLEMENTED`; do not create fake PASS results.

| ID | Module | Scenario / Steps | Expected result | Priority |
|---|---|---|---|---|
| MF-F-001 | Landing | Open home page | Page loads without fatal UI errors; public content is visible | P1 |
| MF-F-002 | Campaign list | Open campaign listing | Only eligible/public campaigns are shown | P1 |
| MF-F-003 | Campaign list | Search using an existing campaign keyword | Matching campaigns appear | P2 |
| MF-F-004 | Campaign list | Search using a non-matching keyword | Empty state appears; app remains stable | P2 |
| MF-F-005 | Campaign filters | Apply each implemented category filter | Results match selected category | P2 |
| MF-F-006 | Campaign filters | Apply urgency filter | Results match urgency selection | P2 |
| MF-F-007 | Campaign sort | Change sort order | Results follow selected sort order | P2 |
| MF-F-008 | Pagination | Move next/previous page | Correct page records display without duplicates or gaps | P2 |
| MF-F-009 | Campaign details | Open a campaign | Correct patient/campaign summary, target, raised amount and status display | P1 |
| MF-F-010 | Patient | Register as patient with valid data | Account is created and appropriate response/redirect occurs | P1 |
| MF-F-011 | Donor | Register as donor with valid data | Account is created with donor role | P1 |
| MF-F-012 | Login | Login with valid credentials | User is authenticated and routed to permitted area | P0 |
| MF-F-013 | Login | Login with incorrect password | Clear error; no session is created | P0 |
| MF-F-014 | Demo login | Select each available demo role | Correct role is selected; session permissions match role | P1 |
| MF-F-015 | Session | Refresh after login | Session behavior matches implementation; protected page remains protected | P1 |
| MF-F-016 | Logout | Logout and revisit protected route | Session is cleared and access is denied/redirected | P0 |
| MF-F-017 | Profile | View own profile | Correct current user's profile is shown | P2 |
| MF-F-018 | Profile | Update valid profile fields | Changes persist after refresh | P2 |
| MF-F-019 | Patient campaign | Complete campaign wizard with valid synthetic data | Campaign submission is saved with pending/review status as designed | P1 |
| MF-F-020 | Patient campaign | Save/continue between wizard steps, if supported | Entered values persist correctly | P2 |
| MF-F-021 | Patient upload | Upload permitted synthetic document | File is accepted and associated with correct campaign | P1 |
| MF-F-022 | Patient upload | View verification status | Patient sees current status and relevant feedback | P1 |
| MF-F-023 | Hospital | Open verification queue | Only eligible cases are listed | P1 |
| MF-F-024 | Hospital | Review a pending case and approve it | Review decision and reviewer metadata persist | P0 |
| MF-F-025 | Hospital | Reject a pending case with reason, if supported | Rejection status/reason persist and are visible to authorized users | P1 |
| MF-F-026 | Hospital | Update surgical/treatment estimate | Valid estimate persists and is reflected consistently | P1 |
| MF-F-027 | Admin campaign | Approve a hospital-reviewed campaign | Campaign becomes publicly visible only according to approval rules | P0 |
| MF-F-028 | Admin campaign | Suspend an active campaign | Campaign is no longer eligible for new donations if that is the rule | P0 |
| MF-F-029 | Donor | Create donation order for an eligible campaign | Sandbox order/intent is created and linked to donor and campaign | P0 |
| MF-F-030 | Donor | Complete successful simulated payment verification | Donation is recorded once; campaign raised total updates correctly | P0 |
| MF-F-031 | Donor | View donation history | Only current donor's donations appear | P1 |
| MF-F-032 | Donor | Open a donation receipt | Receipt values match stored donation and donor details | P1 |
| MF-F-033 | Donor | Print/download receipt, if supported | Receipt is readable and contains correct transaction reference | P2 |
| MF-F-034 | Donor | Submit refund request for own eligible donation | Request is created with pending status | P1 |
| MF-F-035 | Admin | Review and update refund request | Status and admin decision persist; audit trail is created if implemented | P1 |
| MF-F-036 | Treatment | Hospital publishes a milestone | Authorized milestone is saved | P1 |
| MF-F-037 | Treatment | View campaign treatment timeline | Milestones appear in correct chronological order | P1 |
| MF-F-038 | NGO | Open NGO directory | Accredited/public NGOs are displayed according to rules | P2 |
| MF-F-039 | NGO | Open NGO dashboard | Pool, balance and allocation figures match persisted records | P1 |
| MF-F-040 | NGO | Allocate funds to an eligible hospital bill | Allocation is saved and balance is updated exactly once | P0 |
| MF-F-041 | NGO | Transfer a case shortfall to another NGO | Transfer is recorded and source/destination balances remain consistent | P0 |
| MF-F-042 | Admin | Open admin dashboard | Metrics and charts load and match underlying records | P2 |
| MF-F-043 | Admin | View user directory | Users and statuses are displayed | P2 |
| MF-F-044 | Admin | Deactivate a test user | User status changes and future access follows policy | P0 |
| MF-F-045 | Admin | Reactivate a deactivated test user | User can authenticate again if policy allows | P1 |
| MF-F-046 | Admin | Accredit/de-accredit an organization | Organization status persists and affects eligibility as designed | P1 |
| MF-F-047 | Admin | View audit logs | Authorized admin can see relevant events with timestamps/actor | P1 |
| MF-F-048 | Notifications | Trigger an implemented notification event | Correct recipient receives in-app notification; no unrelated user receives it | P2 |
| MF-F-049 | Cross-role | Patient submits → hospital reviews → admin approves | State transitions follow defined workflow | P0 |
| MF-F-050 | Cross-role | Donor donates → receipt/history reflects donation | Same donation ID and amount are consistent across views | P0 |
| MF-F-051 | Cross-role | Hospital publishes update → patient/donor views timeline | Authorized viewers see the same published update | P1 |
| MF-F-052 | Cross-role | NGO allocation → admin audit/dashboard | Allocation is reflected consistently | P1 |
