Calquro Unpaid leave reference
==============================

Overview
--------

The **Unpaid leave** tile works out an employee's pay for one month after unpaid days are taken off.
It is part of Calquro, a free payroll calculator for Malaysia and Singapore.

You choose the month, enter the salary and the number of unpaid days, and Calquro shows the pay, the
deduction and the working. Each country has its own fields and its own method. For a step-by-step
example, see the :doc:`Calquro first calculation tutorial <tutorial-first-calculation>`.

Fields
------

Choose **Malaysia** or **Singapore** at the top of the tile, then fill in the fields below. Enter
monthly amounts.

+--------------------------------------+-----------+------------------------------------------+
| Field                                | Country   | Description                              |
+======================================+===========+==========================================+
| Month                                | Both      | The month you are working out. It shows  |
|                                      |           | the current month at first.              |
+--------------------------------------+-----------+------------------------------------------+
| Monthly salary (RM)                  | Malaysia  | The monthly salary before any deduction. |
+--------------------------------------+-----------+------------------------------------------+
| Monthly gross rate of pay (S$)       | Singapore | Basic pay plus contractual allowances.   |
|                                      |           | Leave out overtime, bonus, AWS,          |
|                                      |           | reimbursements, productivity incentive,  |
|                                      |           | and travel, food and housing allowances. |
+--------------------------------------+-----------+------------------------------------------+
| Unpaid days                          | Malaysia  | The days without pay. It can be a half   |
|                                      |           | day, for example 0.5.                    |
+--------------------------------------+-----------+------------------------------------------+
| No-pay days                          | Singapore | The days without pay. It can be a half   |
|                                      |           | day, for example 0.5.                    |
+--------------------------------------+-----------+------------------------------------------+
| Method                               | Malaysia  | Choose **Calendar days (Employment Act   |
|                                      |           | s.18A)** or **26-day daily rate (company |
|                                      |           | practice)**. See `Methods and absence    |
|                                      |           | types <#methods-and-absence-types>`__.   |
+--------------------------------------+-----------+------------------------------------------+
| Days required to work a week         | Singapore | Choose **5 days (Mon to Fri)**, **5.5    |
|                                      |           | days (Mon to Fri, half-day Saturday)**   |
|                                      |           | or **6 days (Mon to Sat)**. Sunday is    |
|                                      |           | the rest day. The choices are the same   |
|                                      |           | as in the Ministry of Manpower (MOM)     |
|                                      |           | working days table.                      |
+--------------------------------------+-----------+------------------------------------------+
| Type of absence                      | Singapore | Choose **Approved no-pay leave** or      |
|                                      |           | **Unauthorised absence**. See `Methods   |
|                                      |           | and absence                              |
|                                      |           | types <#methods-and-absence-types>`__.   |
+--------------------------------------+-----------+------------------------------------------+
| Working days in the month (optional) | Singapore | Leave it empty to let Calquro count the  |
|                                      |           | working days. Type a number to use your  |
|                                      |           | own, for example from the MOM table.     |
|                                      |           | Calquro hides this field for             |
|                                      |           | **Unauthorised absence**.                |
+--------------------------------------+-----------+------------------------------------------+

Result
------

The result starts with the pay for the month. In Malaysia the label is **Pay for** and the month,
for example **Pay for December 2026**. In Singapore it is **Salary for** and the month. Under it, a
line such as **Deduction RM193.55 for 2 unpaid day(s)** shows the amount taken off and the number of
unpaid days.

Below that is a table with two columns, **Step** and **Working**. Tap **Copy working** to copy the
table as text, for example to paste into an email or a payroll note.

Working table
-------------

The rows depend on the country and the choices you make.

+----------------------------------+---------------------------+----------------------------------+
| Country and choice               | Step                      | Working                          |
+==================================+===========================+==================================+
| Malaysia, calendar days          | **Days in month**         | The calendar days in the month.  |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, calendar days          | **Days paid**             | Days in month − unpaid days.     |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, calendar days          | **Pay**                   | Monthly salary × days paid ÷     |
|                                  |                           | days in month.                   |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, calendar days          | **Deduction**             | Monthly salary − pay.            |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, 26-day rate            | **Daily rate**            | Monthly salary ÷ 26.             |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, 26-day rate            | **Deduction**             | Monthly salary × unpaid days ÷   |
|                                  |                           | 26.                              |
+----------------------------------+---------------------------+----------------------------------+
| Malaysia, 26-day rate            | **Pay**                   | Monthly salary − deduction.      |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, approved no-pay leave | **Working days in month** | The working days for the week    |
|                                  |                           | you chose, followed by           |
|                                  |                           | **calculated**. If you typed     |
|                                  |                           | your own number, it is followed  |
|                                  |                           | by **entered by you**.           |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, approved no-pay leave | **Days worked**           | Working days in month − no-pay   |
|                                  |                           | days.                            |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, approved no-pay leave | **Pay**                   | Monthly gross rate of pay ÷      |
|                                  |                           | working days in month × days     |
|                                  |                           | worked.                          |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, approved no-pay leave | **Deduction**             | Monthly gross rate of pay − pay. |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, unauthorised absence  | **Daily rate**            | 12 × monthly gross rate of pay ÷ |
|                                  |                           | (52 × days required a week).     |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, unauthorised absence  | **Deduction**             | 12 × monthly gross rate of pay × |
|                                  |                           | no-pay days ÷ (52 × days         |
|                                  |                           | required a week).                |
+----------------------------------+---------------------------+----------------------------------+
| Singapore, unauthorised absence  | **Pay**                   | Monthly gross rate of pay −      |
|                                  |                           | deduction.                       |
+----------------------------------+---------------------------+----------------------------------+

Calquro rounds each amount to the nearest sen (Malaysia) or cent (Singapore). The **Daily rate** is
shown rounded, but the deduction for unauthorised absence in Singapore uses the unrounded rate, so
multiplying the shown rate by the days may differ by a cent.

Methods and absence types
-------------------------

**Malaysia**

-  **Calendar days (Employment Act s.18A):** pay is the salary for the days paid, divided by the
   days in the month. Calquro uses this method in the tutorial and by default.
-  **26-day daily rate (company practice):** the daily rate is the salary divided by 26. Some
   companies use this rate. The Act's own formula for an incomplete month (s.18A) uses the days in
   the month. The Act uses 26 days (monthly wage ÷ 26) for leave encashment and annual leave pay
   (s.60I).

**Singapore**

-  **Approved no-pay leave:** Calquro uses the MOM formula for an incomplete month: monthly gross
   rate of pay ÷ working days in the month × days actually worked. Working days include public
   holidays that fall on a working day. Days worked include public holidays, paid hospitalisation
   leave and annual leave, if the employee is entitled.
-  **Unauthorised absence:** the deduction is the gross rate of pay for one day, which is 12 ×
   monthly gross ÷ (52 × days required a week), for each day.

Messages
--------

Calquro shows a message instead of a result when it cannot work out the amounts.

+---------------------------+-----------+---------------------------+---------------------------+
| Message                   | Country   | Why you see it            | What to do                |
+===========================+===========+===========================+===========================+
| Choose the month.         | Both      | **Month** is empty.       | Choose a month.           |
+---------------------------+-----------+---------------------------+---------------------------+
| Enter the monthly salary  | Both      | The salary or gross rate  | Enter the amount.         |
| to see the result.        |           | of pay is empty. This is  |                           |
|                           |           | a hint, and it shows      |                           |
|                           |           | before you enter          |                           |
|                           |           | anything.                 |                           |
+---------------------------+-----------+---------------------------+---------------------------+
| Enter the number of days. | Both      | **Unpaid days** or        | Enter the days, using 0   |
|                           |           | **No-pay days** is empty. | or more.                  |
|                           |           | For unauthorised absence  |                           |
|                           |           | in Singapore, it also     |                           |
|                           |           | shows when the number is  |                           |
|                           |           | below 0.                  |                           |
+---------------------------+-----------+---------------------------+---------------------------+
| Unpaid days cannot be     | Malaysia  | **Unpaid days** is more   | Enter a number from 0 up  |
| more than the days in the |           | than the days in the      | to the days in the month. |
| month.                    |           | month, or below 0.        |                           |
+---------------------------+-----------+---------------------------+---------------------------+
| No-pay days cannot be     | Singapore | **No-pay days** is more   | Enter a number from 0 up  |
| more than the working     |           | than the working days in  | to the working days in    |
| days in the month.        |           | the month, or below 0.    | the month.                |
|                           |           | This applies to approved  |                           |
|                           |           | no-pay leave.             |                           |
+---------------------------+-----------+---------------------------+---------------------------+

Notes below the result
----------------------

Calquro shows these notes under the table. Each country has its own set.

+-----------+---------+-----------------------+------------------------------------+
| Country   | Type    | When                  | Text                               |
+===========+=========+=======================+====================================+
| Malaysia  | Warning | Always                | The Employment Act formula (s.18A) |
|           |         |                       | applies to employees on a monthly  |
|           |         |                       | rate of pay in Peninsular Malaysia |
|           |         |                       | and Labuan, whatever the salary.   |
|           |         |                       | In Sabah and Sarawak, check the    |
|           |         |                       | local labour law. This uses the    |
|           |         |                       | same method.                       |
+-----------+---------+-----------------------+------------------------------------+
| Malaysia  | Note    | Always                | Fines and penalty deductions are   |
|           |         |                       | not allowed.                       |
+-----------+---------+-----------------------+------------------------------------+
| Malaysia  | Note    | Always                | Each amount is rounded to the      |
|           |         |                       | nearest sen, and the total is the  |
|           |         |                       | sum of the rounded lines.          |
+-----------+---------+-----------------------+------------------------------------+
| Malaysia  | Note    | 26-day rate           | Some companies use a 26-day rate.  |
|           |         |                       | The Act's own formula for an       |
|           |         |                       | incomplete month (s.18A) uses the  |
|           |         |                       | days in the month. The Act uses 26 |
|           |         |                       | days (monthly wage ÷ 26) for leave |
|           |         |                       | encashment and annual leave pay    |
|           |         |                       | (s.60I).                           |
+-----------+---------+-----------------------+------------------------------------+
| Singapore | Note    | Approved no-pay leave | Formula from MOM: monthly gross    |
|           |         |                       | rate of pay ÷ working days in the  |
|           |         |                       | month × days actually worked.      |
|           |         |                       | No-pay leave is treated as an      |
|           |         |                       | incomplete month. Working days     |
|           |         |                       | include public holidays that fall  |
|           |         |                       | on a working day. Days worked      |
|           |         |                       | include public holidays, paid      |
|           |         |                       | hospitalisation leave and annual   |
|           |         |                       | leave, if entitled.                |
+-----------+---------+-----------------------+------------------------------------+
| Singapore | Note    | Approved no-pay leave | Working days are counted from the  |
|           |         |                       | calendar: Sunday is the rest day,  |
|           |         |                       | and a half-day Saturday counts as  |
|           |         |                       | 0.5. If your table from MOM        |
|           |         |                       | differs, type its number in the    |
|           |         |                       | working days box.                  |
+-----------+---------+-----------------------+------------------------------------+
| Singapore | Note    | Unauthorised absence  | Unauthorised absence is deducted   |
|           |         |                       | at the gross rate of pay for one   |
|           |         |                       | day: 12 × monthly gross ÷ (52 ×    |
|           |         |                       | days required a week).             |
+-----------+---------+-----------------------+------------------------------------+
| Singapore | Note    | Both types            | MOM does not state a rounding rule |
|           |         |                       | here. Amounts are rounded to the   |
|           |         |                       | nearest cent. If the MOM           |
|           |         |                       | calculator differs by a cent,      |
|           |         |                       | trust MOM.                         |
+-----------+---------+-----------------------+------------------------------------+

What the tile does not cover
----------------------------

The tile works out the pay for one month. These are not included:

-  **Allowances and bonuses.** Only the salary you enter is used. In Singapore, enter the gross rate
   of pay as described in the **Monthly gross rate of pay (S$)** field.
-  **Statutory contributions.** EPF, SOCSO, EIS and CPF are not calculated. In Malaysia, PCB is not
   calculated either.
-  **More than one month.** Work out each month on its own.
-  **Other deductions.** Calquro works out the deduction for unpaid days only.

The result is an estimate. Check it against your payroll system and, for Singapore, against the MOM
calculator.

Sources
-------

The tile shows these official sources under the result. Calquro's rules were last checked on 18
December 2026.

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
