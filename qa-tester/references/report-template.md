# QA report template

Copy this structure into the report file. Delete sections that do not apply; do not leave empty headings.

```
# <Product name>: End-to-End QA Report

Environment: <URL> (<QA/staging/demo>). Tested <date> as <login/role>.
All records created are synthetic QA test data. No real payments. No code or configuration was changed.

## 1. Test data register
| Stage | Record id | Notes |

## 2. Coverage
Executed: <list of flows>
Not covered / partly covered: <list, with the reason>
Counts: ~<N> checks: <P> passed, <F> failed/defect, <O> observations, <U> areas untested.

## 3. Calculations and reconciliations verified
- <what matched, with the numbers>

## 4. Bugs
| ID | Module / screen | Severity | Summary | Steps | Expected vs actual | Evidence | Suggested fix |

## 5. Financial and data-integrity findings
## 6. Usability findings (first-time user view)
## 7. What worked well
## 8. Missing features and improvements
## 9. Go / no-go
Verdict: GO / CONDITIONAL GO / NO-GO.
Why: <2-4 sentences>.
To reach go: <ordered list of fixes>.
Side effects left in the environment: <records changed or created on pre-existing data>.
```

## One bug, filled in (example of the expected level of detail)

| Field | Content |
|---|---|
| ID | B-07 |
| Module / screen | Quality check, Road Test tab |
| Severity | Medium |
| Summary | "Performed by" saved as the logged-in user instead of the person selected |
| Steps | 1. Open a QC with road test required. 2. Choose "A. Person" in Test performed by. 3. Fill odometer values and record. 4. Look at Recorded Tests. |
| Expected | Performed by = A. Person |
| Actual | Performed by = the admin account |
| Evidence | QC-000087, Recorded Tests row dated 10/12 22:50 |
| Suggested fix | Map the selected technician id in the save payload |

## Severity quick guide
Critical: wrong money, data loss, security hole, flow cannot be completed.
High: corrupts shared data or breaks a downstream feature; workaround exists.
Medium: wrong or confusing behaviour with limited impact; missing validation.
Low: cosmetic, copy, small inconsistency.
