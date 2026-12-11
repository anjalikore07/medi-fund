# 05 — Validation and Negative Test Cases

Use synthetic values only. Do not submit real medical information.

| ID | Field / workflow | Input or condition | Expected result |
|---|---|---|---|
| MF-NEG-001 | Registration | Missing required field | Field-level validation; no account created |
| MF-NEG-002 | Registration | Invalid email format | Rejected |
| MF-NEG-003 | Registration | Duplicate email with case variation | Duplicate prevented according to normalization policy |
| MF-NEG-004 | Registration | Password below configured minimum | Rejected with safe guidance |
| MF-NEG-005 | Login | Empty email/password | Validation error |
| MF-NEG-006 | Login | Leading/trailing whitespace | Trim/validation behavior consistent and safe |
| MF-NEG-007 | Profile | Extremely long text | Rejected or safely constrained |
| MF-NEG-008 | Campaign | Missing title/description/required fields | Submission rejected |
| MF-NEG-009 | Campaign | Negative target amount | Rejected |
| MF-NEG-010 | Campaign | Zero target amount | Rejected unless explicitly supported |
| MF-NEG-011 | Campaign | Non-numeric amount | Rejected |
| MF-NEG-012 | Campaign | Excessively large amount | Boundary validation; no overflow or incorrect totals |
| MF-NEG-013 | Campaign | Invalid category/urgency enum | Rejected or mapped only to documented allowed values |
| MF-NEG-014 | Campaign | Duplicate submission by double-click/retry | No unintended duplicate record |
| MF-NEG-015 | Campaign | Nonexistent campaign ID | Controlled 404 |
| MF-NEG-016 | Hospital review | Review an already-finalized case | State transition rejected or safely handled |
| MF-NEG-017 | Admin status | Invalid status value | Rejected |
| MF-NEG-018 | Donation | Missing campaign ID | Rejected |
| MF-NEG-019 | Donation | Missing amount | Rejected |
| MF-NEG-020 | Donation | Zero/negative amount | Rejected |
| MF-NEG-021 | Donation | Amount exceeds allowed limit | Rejected or handled by explicit business rule |
| MF-NEG-022 | Donation | Donate to suspended/unapproved campaign | Rejected |
| MF-NEG-023 | Payment verify | Unknown order/transaction ID | Rejected |
| MF-NEG-024 | Payment verify | Amount/currency differs from created order | Rejected |
| MF-NEG-025 | Payment verify | Replay same successful verification | No duplicate donation or double increment |
| MF-NEG-026 | Receipt | Malformed receipt ID | Controlled 400/404 |
| MF-NEG-027 | Refund | Refund for unrelated donor's donation | Denied |
| MF-NEG-028 | Refund | Duplicate pending refund request | Prevented or handled by defined policy |
| MF-NEG-029 | Treatment update | Empty milestone or invalid stage | Rejected |
| MF-NEG-030 | Treatment update | Invalid date/order | Rejected or normalized according to policy |
| MF-NEG-031 | NGO allocation | Negative/zero amount | Rejected |
| MF-NEG-032 | NGO allocation | Amount greater than available balance | Rejected; balance unchanged |
| MF-NEG-033 | NGO allocation | Ineligible/unverified hospital or case | Rejected according to eligibility rules |
| MF-NEG-034 | NGO transfer | Transfer to same NGO | Rejected unless explicitly allowed |
| MF-NEG-035 | NGO transfer | Amount greater than available pool | Rejected; both balances unchanged |
| MF-NEG-036 | NGO transfer | Invalid destination NGO | Rejected |
| MF-NEG-037 | Admin user status | Nonexistent user ID | Controlled 404 |
| MF-NEG-038 | Organization accreditation | Unsupported organization type/status | Rejected |
| MF-NEG-039 | Search/filter | Special characters or long query | Safe response; no server error |
| MF-NEG-040 | Pagination | Page 0, negative page, huge page, limit 0/negative | Defaults or validation; no crash |
| MF-NEG-041 | Upload | Empty file | Rejected |
| MF-NEG-042 | Upload | File exceeds configured limit | Rejected |
| MF-NEG-043 | Upload | Spoofed extension/MIME mismatch | Rejected based on content/type validation |
| MF-NEG-044 | Network | Database unavailable | Controlled error; no sensitive stack trace |
| MF-NEG-045 | Network | Frontend API timeout/server unavailable | User-friendly error and retry behavior |
| MF-NEG-046 | Concurrent update | Two actions change same balance/campaign total | No lost update or negative balance |
| MF-NEG-047 | Empty data | Dashboard has no records | Useful empty state; no chart crash |
| MF-NEG-048 | Refresh | Refresh nested route directly | App route resolves correctly or displays controlled not-found |
