# 06 — Regression, Usability and Compatibility

| ID | Area | Check | Expected |
|---|---|---|---|
| MF-REG-001 | Authentication | Login/logout still works after changes | No regression |
| MF-REG-002 | Role routing | Each role lands on correct dashboard | No role mix-up |
| MF-REG-003 | Authorization | Direct URL/API access remains protected | No bypass |
| MF-REG-004 | Campaign | Create, approve, list and detail flow | Status and totals remain consistent |
| MF-REG-005 | Donation | Successful sandbox donation | Exactly one donation and correct campaign total |
| MF-REG-006 | Receipt | Receipt values after donation | Correct and stable |
| MF-REG-007 | Refund | Submit and review refund | Correct status transitions |
| MF-REG-008 | NGO | Allocation and transfer | Balances remain consistent |
| MF-REG-009 | Audit | Admin actions create expected audit entries | Audit trail retained |
| MF-REG-010 | Persistence | Refresh/re-login after updates | Saved data remains |
| MF-REG-011 | Empty states | No campaigns/donations/updates | No broken UI |
| MF-REG-012 | Error states | API 4xx/5xx | Helpful message; no blank screen |
| MF-REG-013 | Responsive | Narrow mobile viewport | Controls usable; no horizontal overflow |
| MF-REG-014 | Responsive | Tablet viewport | Layout remains readable |
| MF-REG-015 | Desktop | Common desktop viewport | Dashboard and tables render correctly |
| MF-REG-016 | Navigation | Back/forward and direct nested URL | Routing behaves correctly |
| MF-REG-017 | Accessibility | Keyboard navigation and visible focus | Main actions operable by keyboard |
| MF-REG-018 | Accessibility | Form labels and error messages | Inputs have understandable labels |
| MF-REG-019 | Accessibility | Color contrast and status indicators | Information is not conveyed by color alone |
| MF-REG-020 | Browser | Current Chrome/Edge/Firefox if supported | Core workflows work consistently |
| MF-REG-021 | Performance | Campaign list with larger seeded dataset | Acceptable response/render time; no obvious freeze |
| MF-REG-022 | Performance | Dashboard charts with empty/large data | Stable rendering |
| MF-REG-023 | Build | Frontend production build | Build completes without errors |
| MF-REG-024 | Server | Backend startup and health endpoint | Starts and responds correctly |
| MF-REG-025 | Database | Seed script run on clean test DB | Seed completes without duplicate/corrupt data |
| MF-REG-026 | Data integrity | Campaign total equals verified donation sum per business rule | No mismatch |
| MF-REG-027 | Data integrity | NGO balance equals opening balance + credits − allocations/transfers per rule | No mismatch |
| MF-REG-028 | Data integrity | Duplicate retries do not duplicate financial records | Idempotent behavior |
