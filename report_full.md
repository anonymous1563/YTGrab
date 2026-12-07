# HMS Medico bug bounty report

**Student Lab · 6–7 December 2026 · [Target application](https://hms-medico-77w5.vercel.app/)**

## Table of contents

[Executive summary](#executive-summary) · [Scope and methodology](#scope-and-methodology) · [Coverage matrix](#coverage-matrix) · [Severity classification](#severity-classification) · [Consolidated findings](#consolidated-findings) · [High](#high) · [Medium](#medium) · [Low](#low) · [Security and limitations](#security-and-limitations) · [Remediation roadmap](#remediation-roadmap) · [Completeness audit](#completeness-audit)

## Executive summary

HMS Medico had **13 independently verified findings** across the tested hospital workflows. All **13 were functional bugs**. **0 security vulnerabilities** were confirmed.

| Critical | High | Medium | Low | Informational | Total |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 3 | 9 | 1 | 0 | 13 |

Two invoices each understated charges by **₹16.55**. A routine brand edit erased a confirmed two-unit stock increase in each of two trials. Two partially paid invoices rejected the exact amount shown as due. These failures warrant immediate attention because ordinary actions produced incorrect financial or inventory records or prevented settlement.

Other failures affected scheduling, patient identification, visit chronology, search and dashboard accuracy. Testing used synthetic data and simulated cash. No real financial loss, patient harm, unauthorized access or privacy breach was demonstrated. The lab configuration left important access controls untested.

## Scope and methodology

The assessment covered ten sidebar destinations, two linked pages and the six patient-chart tabs. The [inventory](reconnaissance.md), [functional tests](functional_bugs.md), [security review](security_findings.md) and [edge cases](edge_cases.md) were reconciled against the [independent verification](verified_findings.md) dated **7 December 2026**. This report reviews those runs. It adds no live test results.

- **Execution.** The investigation exercised the rendered interface with the in-app browser and Playwright-driven Chrome with UK English and Asia/Kolkata time. Scripted interactions exercised forms, filters, reloads, separate contexts and two tabs. Manual comparisons checked arithmetic, labels, controls and agreement between modules.
- **Observations.** Normal browser traffic, console output, cookies, validation messages and rendered text were inspected. Sampled reconnaissance reads returned HTTP 200 without console warnings or errors. Later payment rejections were distinguished from rate limiting.
- **Verification.** Each finding reproduced in two completed comparisons. Percentages describe those comparisons only. A view or snapshot is identified explicitly where it replaces a separate transaction. Confidence is high within the stated conditions. No implementation root cause was established.
- **Evidence.** Relative links point to original captures or masked copies in `evidence/report/`. Matching filenames preserve provenance. Synthetic aliases, fictional inputs and short invoice suffixes allow comparison without publishing full record IDs. Event times are included where visible. Individual screenshot times were unavailable.

## Coverage matrix

Cells describe observed checks. A dash means no applicable result was recorded. Rows overlap across workflows and cannot be added to obtain test counts.

| Module | Tests Executed | Passed | Failed | Not Tested | Verified Findings |
| --- | --- | --- | --- | --- | --- |
| Overview | Cards, queues, visit links | Today’s date and status carried over | Past visits, reversed counts | All aggregate definitions | HMS-05, HMS-09 |
| Patients | Create, edit, search, discard, deactivate, page | Trimming, rename, discard, deactivation | Birth date, phone, page labels | Physical deletion, sorting | HMS-07, HMS-08, HMS-13 |
| Care team | Create clinician, select, compare counts | Pickers resolved clinician | Overview count | Availability enforcement | HMS-09 |
| Appointments | Book, conflict, cancel, rebook, page | Duplicates and overlaps blocked, cancelled slot reusable | Zero minutes, numbering mismatch | Full status lifecycle | HMS-06, HMS-13 |
| Medical records | Compare pickers, save visits | Valid follow-up persisted | Earlier dates, missing matches | Prescription lifecycle | HMS-11, HMS-12 |
| Patient chart | Six tabs, cross-check saved entries | Separate fixtures showed their own entries | Incorrect invoices and dates carried through | Cross-account isolation | HMS-01, HMS-06, HMS-11 |
| Laboratory | Order, collect, enter result, inspect chart | Synthetic results appeared | — | Final release policy | — |
| Test catalog | Search, edit, double-click Save | Literal text, one row per double-click | — | Uniqueness policy | — |
| Pharmacy | Stock limits, two tabs, filters | −1, 0 and 1.5 additions blocked | Lost receipt, ignored search | Multi-user contention | HMS-02, HMS-10 |
| Dispensing | Dispense, reconcile ledger and stock | 2 units cost ₹6.50, last 5 cost ₹1.75 | — | Returns | — |
| Billing | Quantities, partial payments, chart | Negative inputs blocked, ₹0.75 settled | Undercharge, rejection, list total | External settlement | HMS-01, HMS-03, HMS-04 |
| Notifications | Filter, blank composition | Empty state, required fields | — | Delivery and retry | — |
| Service status and access | Refresh, cookies, workspace | Nine service rows, advertised lab entry | — | Authenticated sessions and roles | — |
| Navigation and forms | Desktop, mobile widths, blank saves | Linked pages opened, ten forms blocked blanks twice | — | Physical devices, all dialogs | — |

## Severity classification

**High** covers persisted financial or inventory errors and blocked settlement. **Medium** covers misleading operational information, invalid saved records and impaired workflows. **Low** covers inconsistent labels with no demonstrated loss of records. No Critical or Informational finding met the verification criteria. Ratings reflect the independent review and demonstrated business impact.

## Consolidated findings

| Bug ID | Bug Title | Affected Page | Category | Severity | Verification Status |
| --- | --- | --- | --- | --- | --- |
| HMS-01 | Quantity is ignored in invoice amounts | Billing | Functional bug | High | Confirmed |
| HMS-02 | A stale brand edit reverses a stock receipt | Pharmacy | Functional bug | High | Confirmed |
| HMS-03 | Exact balance payments are rejected | Billing | Functional bug | High | Confirmed |
| HMS-04 | The billing list replaces total with balance | Billing | Functional bug | Medium | Confirmed |
| HMS-05 | Historical visits fill the upcoming queue | Overview | Functional bug | Medium | Confirmed |
| HMS-06 | Zero-minute visits are saved as Scheduled | Appointments | Functional bug | Medium | Confirmed |
| HMS-07 | Registration accepts future birth dates | Patients | Functional bug | Medium | Confirmed |
| HMS-08 | Required phone accepts text without digits | Patients | Functional bug | Medium | Confirmed |
| HMS-09 | Dashboard patient and staff counts are reversed | Overview | Functional bug | Medium | Confirmed |
| HMS-10 | Low stock ignores medication name searches | Pharmacy | Functional bug | Medium | Confirmed |
| HMS-11 | Follow-ups can predate their visits | Patient chart | Functional bug | Medium | Confirmed |
| HMS-12 | The standalone record picker misses existing patients | Medical records | Functional bug | Medium | Confirmed |
| HMS-13 | First-page labels differ between lists | Patients and Appointments | Functional bug | Low | Confirmed |

### Reproduction conventions

Use the Student Lab Admin workspace and tester-owned data. For run `{s}` substitute A or B, using `QAWren62A Synthetic` or `QAWren62B Synthetic` and clinician `QAWren62Doc Synthetic`. The registration inputs appear in HMS-07. Click the patient name in Patients to open the chart. Use fresh synthetic equivalents for new records and unoccupied slots. HMS-12 requires the specified existing fixtures. All amounts are INR.

Each **proposed regression** uses its finding’s preconditions and defines the scenario and acceptance criteria for a future retest. These fixes and regression tests have not been run.

## High

### HMS-01 · Quantity is ignored in invoice amounts

**High · Functional bug** · [Billing](https://hms-medico-77w5.vercel.app/#billing) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use Create invoice for each patient with no payments.

**Steps to reproduce**

1. Enter `QAOriole7K26 line {s}`, quantity 2, unit price 12.35. Select **Add another item** and enter `QAOriole7K26 supply {s}`, quantity 3, unit price 2.10.
2. Set tax to 1.25 and discount to 0.50. Save, refresh, filter by patient and select **View**. Match the invoice suffix in chart **Billing**.
3. Repeat in a clean context for B. Create controls with both quantities 1 and first description `QAWren62 single {s}`, retaining prices and adjustments.

**Expected behaviour.** ₹24.70 + ₹6.30 + ₹1.25 − ₹0.50 = **₹31.75**.

**Actual behaviour.** Both saved quantities were correct. Line amounts were ₹12.35 and ₹2.10. The subtotal was ₹14.45. Invoice and chart showed **₹15.20**, identical to the controls.

**Practical impact.** Each saved invoice undercharged by ₹16.55 across both views.

**Reproducibility.** Confirmed in 2/2 invoices after reload (100%). High confidence.

**Evidence.** [Invoice A](evidence/report/multi-A.png) · [B](evidence/report/multi-B.png) · [Chart A](evidence/verified/multi-chart-A.png) · [B](evidence/verified/multi-chart-B.png) · [Control A](evidence/report/multi-single-A.png) · [B](evidence/report/multi-single-B.png)

**Recommended fix.** Compute each line from validated quantity and unit price in fixed precision. Reconcile affected invoices before correcting balances.

**Proposed regression.** Verify quantity pricing by repeating both pairs. Require ₹31.75 and ₹15.20 respectively in details and chart after reload.

### HMS-02 · A stale brand edit reverses a stock receipt

**High · Functional bug** · [Pharmacy](https://hms-medico-77w5.vercel.app/#pharmacy)

**Preconditions.** Create active `QAWren62 Tablet {s}`, brand `Café Ω {s}`, category `QAWren62`, stock 5, reorder level 2, price 0.35, expiry 2028-02-29. Use two tabs in one session.

**Steps to reproduce**

1. Find the medication in both tabs. In tab 2 open **View → Edit details**, append ` revised` to Brand and leave stock untouched at 5.
2. In tab 1 use **Add stock** for 2 units. Save, reload and verify 7.
3. Save tab 2 and search in a fresh context. For comparison add 2 again, reload before editing the brand to `Café Ω {s} current` and reload after saving.

**Expected behaviour.** Preserve the receipt or explicitly resolve the conflict before overwriting stock.

**Actual behaviour.** The stale save silently left the revised brand and 5 units. Both fresh edits retained 7.

**Practical impact.** Two received units disappeared from each count. Staff could reorder unnecessarily or assume stock is unavailable.

**Reproducibility.** Confirmed in 2/2 medications in fresh contexts (100%). High confidence.

**Evidence.** [Editor A](evidence/verified/editor-A.png) · [B](evidence/verified/editor-B.png) · [Receipt A](evidence/verified/received-A.png) · [B](evidence/verified/received-B.png) · [Stale A](evidence/verified/stale-A.png) · [B](evidence/verified/stale-B.png) · [Fresh A](evidence/verified/fresh-A.png) · [B](evidence/verified/fresh-B.png)

**Recommended fix.** Separate stock movements from descriptive edits. Version records and reject conflicting updates.

**Proposed regression.** Repeat the two-tab sequence and a fresh edit. Require 7 units after each completed brand change and no silent overwrite.

### HMS-03 · Exact balance payments are rejected

**High · Functional bug** · [Billing](https://hms-medico-77w5.vercel.app/#billing) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use simulated cash and new single-line invoices, quantity 1, description `QALarkM84 decimals {s} review`, zero tax and discount. First-payment timestamps appear in HMS-04.

**Steps to reproduce**

1. Charge ₹0.30 for A and ₹0.60 for B. Save, refresh, filter by patient and open **View → Record payment**.
2. Pay ₹0.10 for A and ₹0.20 for B with reference `QALarkM84 ledger {s}1`. Reopen in a clean context and confirm Partial.
3. Pay the listed remainder, ₹0.20 or ₹0.40, with reference `QALarkM84 ledger {s}2`. Check chart Billing. Compare with ₹0.25 then ₹0.50 on a ₹0.75 invoice.

**Expected behaviour.** Each payment pair should settle its charge in whole paise.

**Actual behaviour.** Both final entries returned HTTP 400, “Payment exceeds balance”. Details and errors showed `0.19999999999999998` and `0.39999999999999997`. Both charts remained Partial. The control reached Paid with zero due.

**Practical impact.** Staff could not close either invoice using the amount requested.

**Reproducibility.** Confirmed in 2/2 invoices after clean reopening (100%). High confidence.

**Evidence.** [Detail A](evidence/report/balance-detail-A.png) · [B](evidence/report/balance-detail-B.png) · [Error A](evidence/report/rounding-A.png) · [B](evidence/report/rounding-B.png) · [Chart A](evidence/verified/balance-chart-A.png) · [B](evidence/verified/balance-chart-B.png) · [Paid](evidence/report/paid-control.png)

**Recommended fix.** Use integer paise or decimal arithmetic consistently for storage, comparison and display.

**Proposed regression.** Check all three pairs. Require Paid and ₹0.00 after reload. A payment one paisa above the balance must still fail.

## Medium

### HMS-04 · The billing list replaces total with balance

**Medium · Functional bug** · [Billing](https://hms-medico-77w5.vercel.app/#billing) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use the HMS-03 invoices immediately after their first payments, before any rejection. First payments were recorded at 04:47:56.443 and 04:48:20.417 UTC on 7 December 2026.

**Steps to reproduce**

1. Filter by patient and read **Total** and **Balance** for the ₹0.30 and ₹0.60 invoices after paying ₹0.10 and ₹0.20 respectively.
2. Match each suffix in **View** and in a fresh chart’s **Billing** tab. Compare original charge, amount paid and remainder.
3. Compare unpaid rows and the ₹0.75 control after its first ₹0.25 payment.

**Expected behaviour.** Total should retain the original charge while Balance decreases.

**Actual behaviour.** The list showed ₹0.20/₹0.20 and ₹0.40/₹0.40. Charts showed ₹0.30/₹0.20 and ₹0.60/₹0.40. Unpaid rows agreed. The ₹0.75 control also displayed ₹0.50 twice.

**Practical impact.** List-based reconciliation understates charges by the amounts already paid, independently of payment rejection.

**Reproducibility.** Confirmed in 2/2 partial invoices against fresh charts (100%). High confidence.

**Evidence.** [List A](evidence/report/balance-list-A.png) · [B](evidence/report/balance-list-B.png) · [Detail A](evidence/report/balance-detail-A.png) · [B](evidence/report/balance-detail-B.png) · [Chart A](evidence/verified/balance-chart-A.png) · [B](evidence/verified/balance-chart-B.png)

**Recommended fix.** Bind Total to the original charge and Balance to outstanding paise.

**Proposed regression.** Compare unpaid, partial and paid states across all three views. Require invariant totals and balances equal to charges less posted payments.

### HMS-05 · Historical visits fill the upcoming queue

**Medium · Functional bug** · [Overview](https://hms-medico-77w5.vercel.app/#overview) · [Appointments](https://hms-medico-77w5.vercel.app/#appointments)

**Preconditions.** On 7 December 2026 the schedule contained historical Scheduled rows and the future controls from HMS-06.

**Steps to reproduce**

1. From Service status open **Overview** at 1440 × 900. Wait for **Upcoming appointments** and read all five dates.
2. Repeat at 390 × 900 in a clean context. Scroll horizontally to the dates.
3. In Appointments filter by Scheduled and separately by 12 and 13 January 2027. Confirm the 10:00 visits.

**Expected behaviour.** “The next scheduled visits” should exclude elapsed visits.

**Actual behaviour.** Both views showed 31 December 1963, 1 January 1990 twice, 1 January 1999 and 1 January 2000. Future bookings existed.

**Practical impact.** Past entries displaced every visible upcoming slot, obscuring the next arrivals.

**Reproducibility.** Confirmed in 2/2 viewport checks including a clean context (100%). High confidence.

**Evidence.** [Desktop](evidence/verified/past-A.png) · [Mobile](evidence/verified/past-mobile.png) · [12 January](evidence/report/zero-A.png) · [13 January](evidence/report/zero-B.png)

**Recommended fix.** Filter by scheduled start in the hospital time zone before sorting and limiting results.

**Proposed regression.** Mix past and future bookings at both widths. Require only upcoming visits, earliest first, including across midnight.

### HMS-06 · Zero-minute visits are saved as Scheduled

**Medium · Functional bug** · [Appointments](https://hms-medico-77w5.vercel.app/#appointments) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use the review clinician on 12 January 2027 for A and 13 January 2027 for B.

**Steps to reproduce**

1. In **Book appointment** save 10:00–10:30 with reason `QAWren62 normal {s}`.
2. For the same patient, clinician and day enter 12:00 for both times, reason `QAOriole7K26 zero duration {s}`. Save.
3. Refresh and filter by patient and date. Check chart **Appointments** in another context.

**Expected behaviour.** A scheduled interval should end after it starts.

**Actual behaviour.** Both lists and charts retained the 30-minute control and the 12:00–12:00 Scheduled entry.

**Practical impact.** The schedule counts a visit without reserving any time for it.

**Reproducibility.** Confirmed in 2/2 dates after refresh and chart reopening (100%). High confidence.

**Evidence.** [List A](evidence/report/zero-A.png) · [B](evidence/report/zero-B.png) · [Chart A](evidence/verified/zero-chart-A.png) · [B](evidence/verified/zero-chart-B.png)

**Recommended fix.** Enforce end later than start in the form and scheduling service.

**Proposed regression.** Check equal, reversed and 30-minute intervals. Only the valid interval may appear after refresh.

### HMS-07 · Registration accepts future birth dates

**Medium · Functional bug** · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use **Add patient**, surname `Synthetic`, gender `other` and blank optional fields. Numbers below are fictional test inputs.

**Steps to reproduce**

1. Save `QAWren62C` with `2025550163` and `2099-01-17`. Repeat in a clean session for `QAWren62D` with `2025550164` and `2099-01-18`.
2. Search each exact first name in a fresh context and inspect Date of birth.
3. Compare `QAWren62A`, `2025550161`, `1990-01-17` and `QAWren62B`, `2025550162`, `1990-01-18`.

**Expected behaviour.** An existing patient’s birth date cannot follow registration.

**Actual behaviour.** The directory retained both 2099 dates alongside the valid controls.

**Practical impact.** Invalid demographics could mislead staff verifying identity or age.

**Reproducibility.** Confirmed in 2/2 future dates in fresh searches (100%). High confidence.

**Evidence.** [C](evidence/report/dob-C.png) · [D](evidence/report/dob-D.png) · [Control A](evidence/report/dob-A.png) · [B](evidence/report/dob-B.png)

**Recommended fix.** Validate calendar dates against the hospital’s current local date on create and update.

**Proposed regression.** Try yesterday, today and tomorrow. Require the first two dates to persist and tomorrow to be rejected without a new row.

### HMS-08 · Required phone accepts text without digits

**Medium · Functional bug** · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use C and D from HMS-07 with their original numeric contacts.

**Steps to reproduce**

1. Find `QAWren62C` and open **View → Edit details**. Change only Phone to `NOT-A-PHONE-A` and save.
2. Refresh and search again. Repeat on `QAWren62D` with `NOT-A-PHONE-B`. Compare Contact with the original rows.

**Expected behaviour.** A required telephone number must contain dialable digits.

**Actual behaviour.** Both text values replaced the numeric contacts and survived refresh.

**Practical impact.** Staff could lose the only usable telephone contact on the record. No call was attempted.

**Reproducibility.** Confirmed in 2/2 edits after refresh (100%). High confidence.

**Evidence.** [C before](evidence/report/dob-C.png) · [After](evidence/report/phone-C.png) · [D before](evidence/report/dob-D.png) · [After](evidence/report/phone-D.png)

**Recommended fix.** Normalize supported phone formats and validate the resulting number on both write paths.

**Proposed regression.** Submit both strings and a supported numeric contact. Require errors without overwriting saved numbers and successful saving of the valid contact.

### HMS-09 · Dashboard patient and staff counts are reversed

**Medium · Functional bug** · [Overview](https://hms-medico-77w5.vercel.app/#overview) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients) · [Care team](https://hms-medico-77w5.vercel.app/#doctors)

**Preconditions.** Use unfiltered directories and compare all counts in one sitting. Keep staff unchanged.

**Steps to reproduce**

1. Record **Total patients** and **Care team**. Follow **Explore patient directory** and read its footer. Read the Care team footer.
2. Add only `QAWren62Count Synthetic`, phone `2025550166`, birth date `1990-01-19`, gender `other`. Confirm one matching row.
3. Start a fresh context, clear filters and repeat the three-page comparison.

**Expected behaviour.** Only the patient card should increase by one. Each card should match its directory.

**Actual behaviour.** In patient/staff order, cards read 89/237 against directories 237/89. After registration cards read 89/238 against directories 238/89.

**Practical impact.** The dashboard misrepresented both staffing and patient volume.

**Reproducibility.** Confirmed in 2/2 snapshots around one registration, second in a fresh context (100%). High confidence.

**Evidence.** [Cards before](evidence/verified/cards-before.png) · [After](evidence/verified/cards-after.png) · [Patients before](evidence/verified/patients-before.png) · [After](evidence/verified/patients-after.png) · [Staff before](evidence/verified/staff-before.png) · [After](evidence/verified/staff-after.png) · [Registration](evidence/report/counter.png)

**Recommended fix.** Map each card to its corresponding population and reconcile against the directory definitions.

**Proposed regression.** Change patients and staff separately. After each change require only the matching card to move and both totals to agree with their directories.

### HMS-10 · Low stock ignores medication name searches

**Medium · Functional bug** · [Pharmacy](https://hms-medico-77w5.vercel.app/#pharmacy)

**Preconditions.** Leave Category empty. Use queries absent from the full inventory.

**Steps to reproduce**

1. Enter `QAOriole7K26NoMatch1` in **Search medications**, select **Low stock** and apply filters. Check retained input and returned names.
2. Switch only the view to **All medications** and apply. Repeat in a clean context with `QAOriole7K26NoMatch2`.

**Expected behaviour.** A query with no matches in the full set must have none in its subset.

**Actual behaviour.** Each Low stock search returned 48 unrelated rows with the query still visible. Both full-inventory searches were empty. Captures show the first rows.

**Practical impact.** Staff could mistake unrelated results for the requested medication during replenishment.

**Reproducibility.** Confirmed in 2/2 queries across contexts (100%). High confidence.

**Evidence.** [Low 1](evidence/verified/low-A.png) · [All 1](evidence/verified/all-A.png) · [Low 2](evidence/verified/low-B.png) · [All 2](evidence/verified/all-B.png)

**Recommended fix.** Apply the same name predicate in both views before pagination.

**Proposed regression.** Use absent and known low-stock names. Require empty results for misses and only matching low-stock items for hits.

### HMS-11 · Follow-ups can predate their visits

**Medium · Functional bug** · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients) · [Medical records](https://hms-medico-77w5.vercel.app/#emr)

**Preconditions.** Use A and B, born in 1990, and the review clinician.

**Steps to reproduce**

1. Use **Find a patient → New visit record**. Retain the patient, choose the clinician and enter Notes `Synthetic calendar check`.
2. Save diagnosis `QALarkM84 follow-up A` with visit 2024-03-01 and follow-up 2024-02-29. For `QALarkM84 follow-up B` use 2025-01-01 and 2024-12-31.
3. Reopen **Visit history** in a fresh context. Compare `QAWren62 calendar control` with visit 2024-03-01 and follow-up 2024-03-02.

**Expected behaviour.** A linked follow-up should fall on or after the visit.

**Actual behaviour.** Both one-day reversals persisted across leap-day and year-end boundaries. The valid control persisted too.

**Practical impact.** The chart presented follow-up dates already past when the encounters occurred.

**Reproducibility.** Confirmed in 2/2 visits in reopened charts (100%). High confidence.

**Evidence.** [Form A](evidence/verified/visitform-earlierA.png) · [B](evidence/verified/visitform-earlierB.png) · [Saved A](evidence/verified/followup-earlierA.png) · [B](evidence/verified/followup-earlierB.png) · [Control](evidence/verified/followup-laterA.png)

**Recommended fix.** Validate both dates together whenever either date changes.

**Proposed regression.** Repeat both boundary pairs and the later control. Require no reversed dates in history and retention of the valid control.

### HMS-12 · The standalone record picker misses existing patients

**Medium · Functional bug** · [Medical records](https://hms-medico-77w5.vercel.app/#emr) · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients)

**Preconditions.** Use existing `QAOriole7K26A Synthetic` and `QAOriole7K26B Synthetic`. Like C and D after HMS-08, both had future birth dates and nonnumeric contacts.

**Steps to reproduce**

1. Search **Find a patient** for `QAOriole7K26A`. Open the exact chart and select **New visit record**. Check preselection.
2. In a fresh context wait for **Medical records → Create record** to load. Enter the same first name in Patient and let the lookup finish.
3. Compare `QAWren62A` and `QAWren62C` in that picker. Repeat for `QAOriole7K26B` with `QAWren62B` and `QAWren62D`.

**Expected behaviour.** Both entry points should resolve the same eligible records or explain any restriction.

**Actual behaviour.** Both older records were available through their charts. Standalone lookup returned “No matching records” for each while finding all four controls.

**Practical impact.** Staff had to switch workflows and could unnecessarily register a duplicate. The affected population beyond these two records is unknown.

**Reproducibility.** Confirmed in 2/2 specified patients in fresh contexts (100%). High confidence.

**Evidence.** [Directory A](evidence/report/old-directory-A.png) · [B](evidence/report/old-directory-B.png) · [Preselected A](evidence/verified/old-preselect-A.png) · [B](evidence/verified/old-preselect-B.png) · [Miss A](evidence/verified/picker-oldA.png) · [B](evidence/verified/picker-oldB.png) · [Hit A](evidence/report/picker-newA.png) · [B](evidence/report/picker-newB.png) · [C](evidence/report/picker-otherA.png) · [D](evidence/verified/picker-otherB.png)

**Recommended fix.** Align lookup scope and eligibility across both paths. Search the full authorized set before paging.

**Proposed regression.** Compare all six records from both entry points. Require identical eligible selections or a consistent explicit restriction.

## Low

### HMS-13 · First-page labels differ between lists

**Low · Functional bug** · [Patients and chart](https://hms-medico-77w5.vercel.app/#patients) · [Appointments](https://hms-medico-77w5.vercel.app/#appointments)

**Preconditions.** Use ten rows per page, multiple patient pages and no initial filters.

**Steps to reproduce**

1. Open Patients with **Previous** disabled. Read the footer and click **Next** once.
2. Search `QAOriole7K26A` and read the single-result footer. Compare the opening Appointments page with Previous disabled.
3. Repeat in a clean context with `QAOriole7K26B`.

**Expected behaviour.** Equivalent navigation controls should label the first page consistently.

**Actual behaviour.** Patients showed Page 0, then Page 1, then Page 0 for one match. Appointments started at Page 1.

**Practical impact.** A reference to Page 1 points to different positions. No missing rows were demonstrated.

**Reproducibility.** Confirmed in 2/2 navigation sequences including a clean context (100%). High confidence.

**Evidence.** [First A](evidence/verified/p1-A.png) · [B](evidence/verified/p1-B.png) · [Next A](evidence/verified/p2-A.png) · [B](evidence/verified/p2-B.png) · [Filtered A](evidence/verified/pf-A.png) · [B](evidence/verified/pf-B.png) · [Appointments A](evidence/verified/appt-page-A.png) · [B](evidence/verified/appt-page-B.png)

**Recommended fix.** Use a shared one-based page label without changing data offsets.

**Proposed regression.** Check initial, next and filtered views. Require pages 1, 2 and 1 respectively with unchanged row membership.

## Security and limitations

- **Access.** Service status explicitly described automatic Student Lab entry. Only Student Workspace Admin was available. Staff types were directory options. No alternate credentials, permission matrix, sign-out control or session cookie was observed. Protected routes, server authorization, cross-account access, logout, post-logout navigation and cookie attributes remain unverified. Admin analytics was listed as planned.
- **Hardening.** Six synthetic search, billing and lab responses used `Cache-Control: public, max-age=0, must-revalidate`. Shared storage is permitted subject to revalidation for reuse. No cross-user disclosure was observed. Consider `no-store` for confidential responses and omit unused clinical fields from directory results. Both sampled records contained empty allergy and chronic-condition fields. Harmless markup-like text rendered literally in the tested catalog views.
- **Classification.** No security vulnerability was independently confirmed. OWASP, CWE, CVSS, exploit privileges and confidentiality, integrity and availability ratings are therefore unassigned. Functional data errors establish no authorization bypass. These results provide no assurance of production security.
- **Limits.** No source, backend, database or production access was available. Testing covered Chrome and emulated widths, without physical mobile devices, load testing, destructive operations or external payments. Shared data changed over time. Rate-limited attempts were excluded. No raw network archive was supplied. Screenshots establish visible states, with action sequences and response status drawn from the test notes.

## Remediation roadmap

P0 calls for immediate attention, P1 for high-priority fixes, P2 for planned improvements and P3 for minor improvements. Complexity estimates are provisional because implementation details were unavailable.

| Bug ID | Severity | Recommended Fix | Priority | Estimated Complexity |
| --- | --- | --- | --- | --- |
| HMS-01 | High | Recalculate and reconcile invoices | P0 | Medium |
| HMS-02 | High | Protect stock from stale saves | P0 | Medium |
| HMS-03 | High | Compare balances in paise | P0 | Medium |
| HMS-04 | Medium | Separate total and balance | P1 | Low |
| HMS-05 | Medium | Filter before limiting the queue | P1 | Medium |
| HMS-06 | Medium | Validate visit duration | P1 | Low |
| HMS-09 | Medium | Correct population mapping | P1 | Low |
| HMS-11 | Medium | Enforce visit chronology | P1 | Low |
| HMS-07 | Medium | Bound birth dates | P2 | Low |
| HMS-08 | Medium | Validate contact numbers | P2 | Low |
| HMS-10 | Medium | Combine inventory filters | P2 | Low |
| HMS-12 | Medium | Align patient lookup rules | P2 | Unknown |
| HMS-13 | Low | Standardize page labels | P3 | Low |

## Completeness audit

Functional F01–F07 map in order to HMS-01, 05, 06, 07, 08, 10 and 13. Edge cases E01–E05 map to HMS-02, 03, 04, 11 and 12. The controlled registration established S01 as HMS-09. HMS-05 uses the final Medium rating because the evidence shows queue displacement without a demonstrated missed visit. HMS-03 concerns settlement and HMS-04 concerns display before settlement.

Lab result timing, zero-value unpaid rows, adjacent slots, catalog uniqueness and Back navigation lacked a verified rule or impact. They were excluded along with hardening observations and passing controls.

The audit compared source IDs, headings, table rows, severity, required fields, statistics and local evidence paths programmatically. Evidence review checked meaning and security claims. Automated checks alone cannot validate business rules.

| Validation Metric | Result |
| --- | ---: |
| Verified findings in source files | 13 |
| Findings included in report | 13 |
| Missing findings | 0 |
| Duplicate findings | 0 |
| Missing mandatory sections | 0 |
| Invalid evidence references | 0 |
| Inconsistent severity classifications | 0 |
| Incorrect summary statistics | 0 |
| Unsupported claims | 0 |
| Findings coverage | 100% |
