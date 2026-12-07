# HMS Medico findings

Chrome testing in Student Lab on 7 December 2026 confirmed 13 functional bugs using synthetic records. Each finding reproduced in two completed comparisons.

## High severity

**HMS-01** Billing saved quantities of two and three but charged one unit per line. Both invoices and patient charts showed ₹15.20 instead of ₹31.75, understating each charge by ₹16.55.

**HMS-02** Saving a brand edit from an older pharmacy tab silently reduced stock from seven units to five, reversing a confirmed receipt. Fresh edits preserved seven.

**HMS-03** Billing rejected exact payments of ₹0.20 and ₹0.40 as excessive. Both invoices remained partially paid. A ₹0.75 control invoice settled successfully.

## Medium severity

**HMS-04** After partial payment, the billing list displayed the outstanding balance as the original total.

**HMS-05** Historical visits occupied all five upcoming appointment slots despite future bookings.

**HMS-06** Appointments starting and ending at noon persisted as Scheduled.

**HMS-07** Registration accepted birth dates in 2099.

**HMS-08** Required phone fields accepted text without digits.

**HMS-09** Registering a patient increased the dashboard’s staff count. Patient and staff totals were reversed.

**HMS-10** Two unmatched medication searches each returned 48 unrelated low-stock rows.

**HMS-11** Visit history retained follow-ups dated before their encounters.

**HMS-12** The medical record picker missed two patients available through their charts.

## Low severity

**HMS-13** Patients started at Page 0 while Appointments started at Page 1.
