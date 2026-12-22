Calquro New hire or leaver reference
====================================

Overview
--------

The **New hire or leaver** tile works out the pay for part of a month, for example when an employee
joins or leaves during the month. It is part of Calquro, a free payroll calculator for Malaysia and
Singapore.

You choose the month, enter the salary and, if the employee was not paid for the whole month, the
first and last paid day. Calquro shows the pay and the working. Each country has its own method.

Fields
------

Choose **Malaysia** or **Singapore** at the top of the tile, then fill in the fields below.

+--------------------------------------+-----------+------------------------------------------+
| Field                                | Country   | Description                              |
+======================================+===========+==========================================+
| Month                                | Both      | The month you are working out. It shows  |
|                                      |           | the current month at first.              |
+--------------------------------------+-----------+------------------------------------------+
| Monthly salary (RM)                  | Malaysia  | The monthly salary for a full month.     |
+--------------------------------------+-----------+------------------------------------------+
| Monthly gross rate of pay (S$)       | Singapore | Basic pay plus contractual allowances.   |
|                                      |           | Leave out overtime, bonus, AWS,          |
|                                      |           | reimbursements, productivity incentive,  |
|                                      |           | and travel, food and housing allowances. |
+--------------------------------------+-----------+------------------------------------------+
| Days required to work a week         | Singapore | Choose **5 days (Mon to Fri)**, **5.5    |
|                                      |           | days (Mon to Fri, half-day Saturday)**   |
|                                      |           | or **6 days (Mon to Sat)**. Sunday is    |
|                                      |           | the rest day. The choices are the same   |
|                                      |           | as in the Ministry of Manpower (MOM)     |
|                                      |           | working days table.                      |
+--------------------------------------+-----------+------------------------------------------+
| First paid day                       | Both      | The first day the employee is paid in    |
|                                      |           | the month. Leave it empty for the start  |
|                                      |           | of the month.                            |
+--------------------------------------+-----------+------------------------------------------+
| Last paid day                        | Both      | The last day the employee is paid in the |
|                                      |           | month. Leave it empty for the end of the |
|                                      |           | month.                                   |
+--------------------------------------+-----------+------------------------------------------+
| Working days in the month (optional) | Singapore | Leave it empty to let Calquro count the  |
|                                      |           | working days. Type a number to use your  |
|                                      |           | own, for example from the MOM table.     |
+--------------------------------------+-----------+------------------------------------------+

Result
------

The result starts with the pay for the month. In Malaysia the label is **Pay for** and the month. In
Singapore it is **Salary for** and the month. Under it, a line such as **20 paid day(s) out of 31**
shows how many days are paid. In Singapore, the days are working days.

Below that is a table with two columns, **Step** and **Working**. Tap **Copy working** to copy the
table as text.

Working table
-------------

+-----------+---------------------------+----------------------------------------------------------+
| Country   | Step                      | Working                                                  |
+===========+===========================+==========================================================+
| Malaysia  | **Days in month**         | The calendar days in the month.                          |
+-----------+---------------------------+----------------------------------------------------------+
| Malaysia  | **Days paid**             | The first and last paid day, and the number of calendar  |
|           |                           | days between them, both days included.                   |
+-----------+---------------------------+----------------------------------------------------------+
| Malaysia  | **Pay**                   | Monthly salary × days paid ÷ days in month.              |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Working days in month** | The working days for the week you chose, followed by     |
|           |                           | **calculated**. If you typed your own number, it is      |
|           |                           | followed by **entered by you**.                          |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Days worked**           | The first and last paid day, and the number of working   |
|           |                           | days between them. A half-day Saturday counts as 0.5.    |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Pay**                   | Monthly gross rate of pay ÷ working days in month × days |
|           |                           | worked.                                                  |
+-----------+---------------------------+----------------------------------------------------------+

Calquro rounds the pay to the nearest sen (Malaysia) or cent (Singapore).

Messages
--------

Calquro shows a message instead of a result when it cannot work out the amounts.

+--------------------------------+--------------------------------+--------------------------------+
| Message                        | Why you see it                 | What to do                     |
+================================+================================+================================+
| Choose the month.              | **Month** is empty.            | Choose a month.                |
+--------------------------------+--------------------------------+--------------------------------+
| Enter the monthly salary to    | The salary or gross rate of    | Enter the amount.              |
| see the result.                | pay is empty. This is a hint,  |                                |
|                                | and it shows before you enter  |                                |
|                                | anything.                      |                                |
+--------------------------------+--------------------------------+--------------------------------+
| Choose the dates.              | A date is not a valid date.    | Choose the date again, or      |
|                                |                                | clear it to use the start or   |
|                                |                                | end of the month.              |
+--------------------------------+--------------------------------+--------------------------------+
| The dates must fall in the     | A paid day is outside          | Choose dates inside the month, |
| chosen month, and the first    | **Month**, or **First paid     | with the first day on or       |
| day cannot be after the last   | day** is after **Last paid     | before the last day.           |
| day.                           | day**.                         |                                |
+--------------------------------+--------------------------------+--------------------------------+

Notes below the result
----------------------

+-----------+---------+----------------------------------------------------------------------------+
| Country   | Type    | Text                                                                       |
+===========+=========+============================================================================+
| Malaysia  | Warning | The Employment Act formula (s.18A) applies to employees on a monthly rate  |
|           |         | of pay in Peninsular Malaysia and Labuan, whatever the salary. In Sabah    |
|           |         | and Sarawak, check the local labour law. This uses the same method.        |
+-----------+---------+----------------------------------------------------------------------------+
| Malaysia  | Note    | Each amount is rounded to the nearest sen, and the total is the sum of the |
|           |         | rounded lines.                                                             |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | Formula from MOM: monthly gross rate of pay ÷ working days in the month ×  |
|           |         | days actually worked. No-pay leave is treated as an incomplete month.      |
|           |         | Working days include public holidays that fall on a working day. Days      |
|           |         | worked include public holidays, paid hospitalisation leave and annual      |
|           |         | leave, if entitled.                                                        |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | Working days are counted from the calendar: Sunday is the rest day, and a  |
|           |         | half-day Saturday counts as 0.5. If your table from MOM differs, type its  |
|           |         | number in the working days box.                                            |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | MOM does not state a rounding rule here. Amounts are rounded to the        |
|           |         | nearest cent. If the MOM calculator differs by a cent, trust MOM.          |
+-----------+---------+----------------------------------------------------------------------------+

What the tile does not cover
----------------------------

The tile works out the pay for one month. These are not included:

-  **Allowances and bonuses.** Only the salary you enter is used.
-  **Statutory contributions.** EPF, SOCSO, EIS and CPF are not calculated. In Malaysia, PCB is not
   calculated either.
-  **Unpaid leave.** Use the **Unpaid leave** tile. See the :doc:`Unpaid leave reference <reference-unpaid-leave>`.
-  **Unused leave.** Use the **Leave encashment** tile. See the :doc:`Leave encashment reference <reference-leave-encashment>`.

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
