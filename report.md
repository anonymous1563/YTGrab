# HMS Medico | Verified findings

**13 functional bugs** — 3 High, 9 Medium, 1 Low

## High severity

### HMS-01 · Billing
**₹16.55 undercharge per invoice**  
Billing charged one unit per line despite quantities of two and three. Both invoices showed **₹15.20 instead of ₹31.75**.

### HMS-02 · Pharmacy
**Stock fell from 7 to 5**  
Saving a brand change from an older tab reversed a confirmed stock increase. Fresh edits preserved seven units.

### HMS-03 · Payments
**Exact balances rejected**  
The ledger rejected the displayed balances of ₹0.20 and ₹0.40 as overpayments. Both invoices remained partially paid.

## Medium and low severity

Bug ID|Severity|Module|Observed behaviour
---|---|---|---
HMS-04|Medium| Billing| After partial payment, Total and Balance both showed the outstanding amount.
HMS-05|Medium| Overview| Past visits filled all five upcoming slots despite future bookings.
HMS-06|Medium| Appointments| Zero-minute visits remained Scheduled after refresh.
HMS-07|Medium| Patients| Registration accepted birth dates in 2099.
HMS-08|Medium| Patients| Required phone fields accepted text without digits.
HMS-09|Medium| Overview| Patient and staff counts were swapped. Registering a patient increased the staff count.
HMS-10|Medium| Pharmacy| Two unmatched searches each returned 48 unrelated low-stock rows.
HMS-11|Medium| Visit history| Saved follow-ups preceded visits by one day.
HMS-12|Medium| Medical records| The picker missed two patients available through their charts.
HMS-13|Low| Pagination| Patients started on Page 0. Appointments started on Page 1.

## Conclusion

Billing and pharmacy need attention first. Two test invoices understated charges by **₹33.10** in total. Routine brand edits reversed confirmed stock receipts, and exact payments failed to settle two other invoices.
