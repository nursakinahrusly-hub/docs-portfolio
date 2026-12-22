Calquro Salary change: how it works
===================================

This document explains how the **Salary change** tile in Calquro works out the amount payable when a
salary change is paid late. Calquro is a free payroll calculator for Malaysia and Singapore. The
document is for payroll preparers. It explains the ideas behind the method and why the result is
only an estimate. For a description of each field and column, see the :doc:`Salary change reference <reference-salary-change>`.

.. _1-overview:

1. Overview
-----------

A salary change is sometimes found after payroll has already run. For example, a new salary starts
on 12 October, but nobody updates it until December. By then the employee has been paid the old
salary for October and November, and the payroll for December has to include the missing amounts.

The tile treats the months in two different ways:

-  **Earlier months** show only the difference between the new and the old salary, because the old
   salary has already been paid.
-  **The last month** shows the full salary at the new rate, because this is the month being paid
   now.

The total payable is the sum of all the rows.

.. _2-why-earlier-months-show-only-a-difference:

2. Why earlier months show only a difference
--------------------------------------------

The employee was already paid the old salary for the earlier months. If the tile showed the new
salary for those months, the total would pay the same days twice. So it shows only what is still
owed: the new salary minus the old salary.

The difference starts on the date the new salary starts. In the first month, Calquro counts the
difference only for the days from that date. In every later month before the last, it counts the
difference for the whole month.

The last month is different. It is the month you are paying now, so it is not a correction of an
earlier payment. It shows the full salary at the new rate.

.. _3-how-one-period-is-worked-out:

3. How one period is worked out
-------------------------------

Every row uses the same three steps:

1. Take the monthly amount for the row. This is the difference or the new salary, as explained
   above.
2. Divide it by the number of days in the month to get a daily rate.
3. Multiply the daily rate by the number of days in the period.

What counts as a day depends on the country.

+--------------------+----------------------------------+--------------------------------------+
|                    | Malaysia                         | Singapore                            |
+====================+==================================+======================================+
| Days in the month  | Calendar days                    | Working days for the week you choose |
+--------------------+----------------------------------+--------------------------------------+
| Days in the period | Calendar days                    | Working days in the period           |
+--------------------+----------------------------------+--------------------------------------+
| Rest days          | None counted                     | Sunday is a rest day. A half-day     |
|                    |                                  | Saturday counts as 0.5.              |
+--------------------+----------------------------------+--------------------------------------+
| Basis              | Employment Act 1955, section 18A | Ministry of Manpower (MOM) formula   |
|                    |                                  | for an incomplete month              |
+--------------------+----------------------------------+--------------------------------------+

In Malaysia, the section 18A formula applies to employees on a monthly rate of pay in Peninsular
Malaysia and Labuan, whatever the salary. In Sabah and Sarawak, check the local labour law. The tile
uses the same method for everyone.

In Singapore, MOM does not publish an example for a salary change. The tile applies the incomplete
month formula to each period.

Calquro rounds each **Gross pay** to the nearest sen or cent, and the total is the sum of the
rounded rows. It uses the unrounded daily rate in the working. The **Daily rate** column shows the
rate to 2 decimal places only.

.. _4-worked-example-malaysia:

4. Worked example: Malaysia
---------------------------

This example uses invented figures. The old salary is RM4,000.00 and the new salary is RM4,500.00.
The new salary starts on 12 October 2026, and you are paying up to November 2026.

=================== ============= ============ ========= ========== ============
Period cover        Days in month Days working Basic pay Daily rate Gross pay
=================== ============= ============ ========= ========== ============
October 12–31, 2026 31            20           500.00    16.13      322.58
November 1–30, 2026 30            30           4,500.00  150.00     4,500.00
**Total**                                                           **4,822.58**
=================== ============= ============ ========= ========== ============

October is an earlier month, so **Basic pay** is the difference: RM4,500.00 − RM4,000.00 = RM500.00.
The new salary applies from 12 October, which is 20 days out of 31. The **Gross pay** is RM500.00 ×
20 ÷ 31 = RM322.58.

November is the last month, so **Basic pay** is the full new salary and the **Gross pay** is
RM4,500.00. The total payable is RM322.58 + RM4,500.00 = RM4,822.58.

.. _5-worked-example-singapore:

5. Worked example: Singapore
----------------------------

This example uses the same invented figures in Singapore dollars. The old salary is S$4,000.00 and
the new salary is S$4,500.00. The employee works 5 days a week (Monday to Friday). The new salary
starts on 12 October 2026, and you are paying up to November 2026.

=================== ================= ============ ========= ========== ============
Period cover        Workdays in month Days working Basic pay Daily rate Gross pay
=================== ================= ============ ========= ========== ============
October 12–31, 2026 22                15           500.00    22.73      340.91
November 1–30, 2026 21                21           4,500.00  214.29     4,500.00
**Total**                                                               **4,840.91**
=================== ================= ============ ========= ========== ============

October 2026 has 22 working days. From 12 October to the end of the month, 15 of them are working
days. **Basic pay** is the difference, S$500.00, so the **Gross pay** is S$500.00 × 15 ÷ 22 =
S$340.91.

November 2026 has 21 working days. It is the last month, so **Basic pay** is the full new salary and
the **Gross pay** is S$4,500.00. The total payable is S$340.91 + S$4,500.00 = S$4,840.91.

.. _6-other-cases:

6. Other cases
--------------

The new salary starts after the 1st of the last month
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This happens when the start date is in the month you are paying, or when you leave **Pay up to**
empty. There is no earlier month to correct, so the month shows the pay for the whole month in two
rows: the old salary for the days before the start date, and the new salary from the start date.

For example, in Singapore with a 5-day week, an old salary of S$4,000.00 and a new salary of
S$4,500.00 starting on 12 October 2026, Calquro shows S$1,272.73 for 1–11 October at the old salary
and S$3,068.18 for 12–31 October at the new salary. The total payable is S$4,340.91.

The new salary is lower
~~~~~~~~~~~~~~~~~~~~~~~

The difference is then negative, so the earlier months show negative amounts and reduce the total.
For example, in Malaysia, an old salary of RM4,500.00 and a new salary of RM4,000.00 starting on 12
October 2026, paid up to November 2026, give −RM322.58 for October and RM4,000.00 for November. The
total payable is RM3,677.42.

A negative amount means the employee was paid more than the new salary for those days. Check the
official rules on salary deductions before you recover any amount.

.. _7-why-the-result-is-only-an-estimate:

7. Why the result is only an estimate
-------------------------------------

The result may differ from your payroll system for these reasons:

-  Calquro works from the salaries and dates you enter. It does not know about allowances, bonuses,
   unpaid leave or other changes in the same months.
-  It does not calculate statutory contributions. EPF, SOCSO, EIS and CPF are not included, and in
   Malaysia PCB is not included.
-  In Singapore, working days are counted from the calendar. If MOM's working days table for the
   month gives a different number, the result will differ too.
-  MOM does not state a rounding rule for this case, so Calquro rounds to the nearest cent. If the
   MOM calculator differs by a cent, trust MOM.
-  In Malaysia, the section 18A formula applies in Peninsular Malaysia and Labuan. In Sabah and
   Sarawak, check the local labour law.

Check the result against your payroll system and, for Singapore, against the MOM calculator.

Sources
-------

Calquro's rules were last checked on 18 December 2026.

-  Malaysia: `Employment (Amendment) Act 2022, section 18A
   (JTKSM) <https://jtksm.mohr.gov.my/sites/default/files/2023-03/1.%20Employment%20%28Amendment%29%20Act%20A1651%20BI%20%281%29.pdf>`__
-  Malaysia: `Employment Act 1955
   (JTKSM) <https://jtksm.mohr.gov.my/sites/default/files/2023-11/Akta%20Kerja%201955%20%28Akta%20265%29.pdf>`__
-  Singapore: `MOM: monthly and daily
   salary <https://www.mom.gov.sg/employment-practices/salary/monthly-and-daily-salary>`__
-  Singapore: `MOM: calculate pay for an incomplete
   month <https://www.mom.gov.sg/employment-practices/salary/calculate-pay-for-incomplete-month>`__
-  Singapore: `MOM: allowable salary
   deductions <https://www.mom.gov.sg/employment-practices/salary/salary-deductions>`__
