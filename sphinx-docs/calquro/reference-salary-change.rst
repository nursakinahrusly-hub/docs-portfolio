Calquro Salary change reference
===============================

Overview
--------

The **Salary change** tile works out how much to pay when a salary changed on an earlier date and
the change is only being paid now. It is part of Calquro, a free payroll calculator for Malaysia and
Singapore.

You enter the old salary, the new salary, the date the new salary starts and, if you need earlier
months, the month you are paying up to. Calquro lists each period, shows how each amount is worked
out and gives the total payable. For a description of the method, see the :doc:`Salary change explanation <explanation-salary-change>`.

Fields
------

Choose **Malaysia** or **Singapore** at the top of the tile, then fill in the fields below. Enter
monthly salaries. If you have an annual salary, divide it by 12 first.

+------------------------------+----------------+--------------------------------------------------+
| Field                        | Country        | Description                                      |
+==============================+================+==================================================+
| Old salary (RM) or (S$)      | Both           | The monthly salary before the change.            |
+------------------------------+----------------+--------------------------------------------------+
| New salary (RM) or (S$)      | Both           | The monthly salary after the change. It can be   |
|                              |                | higher or lower than the old salary.             |
+------------------------------+----------------+--------------------------------------------------+
| Days required to work a week | Singapore only | Choose **5 days (Mon to Fri)**, **5.5 days (Mon  |
|                              |                | to Fri, half-day Saturday)** or **6 days (Mon to |
|                              |                | Sat)**. Sunday is the rest day. The choices are  |
|                              |                | the same as in the Ministry of Manpower (MOM)    |
|                              |                | working days table.                              |
+------------------------------+----------------+--------------------------------------------------+
| New salary starts on         | Both           | The date the new salary takes effect.            |
+------------------------------+----------------+--------------------------------------------------+
| Pay up to (month)            | Both           | Optional. The last month you are paying. Leave   |
|                              |                | it empty to show only the month the new salary   |
|                              |                | starts. If you fill it in, Calquro lists every   |
|                              |                | month from the start date up to this month. The  |
|                              |                | longest period is 36 months.                     |
+------------------------------+----------------+--------------------------------------------------+

Result
------

The result starts with **Total payable**, the amount to pay in the month you are working on. Under
it, a line such as **for 3 month(s)** shows how many months the total covers.

Below that is a table with one row for each period and a last row, **Total**, which matches **Total
payable**. Tap **Copy working** to copy the table as text, for example to paste into an email or a
payroll note.

Result table
------------

Each row is one period inside one month. The columns are the same for both countries, except for the
third column.

+------------------------------------------------+------------------------------------------------+
| Column                                         | Description                                    |
+================================================+================================================+
| **Period cover**                               | The dates the row covers, for example *October |
|                                                | 22–31, 2026*.                                  |
+------------------------------------------------+------------------------------------------------+
| **Month**                                      | The month name. On a narrow screen, such as a  |
|                                                | phone held upright, Calquro hides this column  |
|                                                | so that the other columns fit.                 |
+------------------------------------------------+------------------------------------------------+
| **Workdays in month** (Singapore) or **Days in | Singapore: the working days in the month for   |
| month** (Malaysia)                             | the week you chose. Sunday is a rest day and a |
|                                                | half-day Saturday counts as 0.5. Malaysia: the |
|                                                | calendar days in the month.                    |
+------------------------------------------------+------------------------------------------------+
| **Days working**                               | The days in the period that are paid at the    |
|                                                | **Basic pay** in the same row. Singapore       |
|                                                | counts working days. Malaysia counts calendar  |
|                                                | days.                                          |
+------------------------------------------------+------------------------------------------------+
| **Basic pay**                                  | The monthly amount used for the row. See the   |
|                                                | list below.                                    |
+------------------------------------------------+------------------------------------------------+
| **Daily rate**                                 | **Basic pay** divided by the third column,     |
|                                                | shown to 2 decimal places.                     |
+------------------------------------------------+------------------------------------------------+
| **Gross pay**                                  | **Basic pay** × **Days working** ÷ the third   |
|                                                | column, rounded to the nearest sen (Malaysia)  |
|                                                | or cent (Singapore). Calquro uses the          |
|                                                | unrounded daily rate, so multiplying the       |
|                                                | rounded **Daily rate** by the days may differ  |
|                                                | by a sen or a cent.                            |
+------------------------------------------------+------------------------------------------------+

The **Basic pay** in each row depends on the month:

-  **Months before the last month:** the new salary minus the old salary, from the start date. A
   full month uses the whole difference.
-  **The last month:** the new salary for the full month.
-  **A start date after the 1st of the last month:** the last month has two rows. The first row is
   the old salary for the days before the start date. The second is the new salary from the start
   date. This also applies when you leave **Pay up to** empty.
-  **A lower new salary:** the difference is negative, so the earlier months show negative amounts,
   which reduce the total.

Messages
--------

Calquro shows a message instead of a result when it cannot work out the amounts.

+--------------------------------+--------------------------------+--------------------------------+
| Message                        | Why you see it                 | What to do                     |
+================================+================================+================================+
| Enter both salaries and the    | One of **Old salary**, **New   | Fill in all three fields.      |
| date the new salary starts.    | salary** or **New salary       |                                |
|                                | starts on** is empty. This is  |                                |
|                                | a hint, and it shows before    |                                |
|                                | you enter anything.            |                                |
+--------------------------------+--------------------------------+--------------------------------+
| The last month cannot be       | **Pay up to** is earlier than  | Choose the same month or a     |
| before the month the new       | the month in **New salary      | later month, or clear **Pay up |
| salary started.                | starts on**.                   | to**.                          |
+--------------------------------+--------------------------------+--------------------------------+
| That is more than 36 months.   | **Pay up to** is more than 36  | Shorten the period. Calquro    |
| Split it into smaller periods. | months after the start date.   | shows no more than 36 months   |
|                                |                                | at a time.                     |
+--------------------------------+--------------------------------+--------------------------------+

Notes below the result
----------------------

Calquro shows these notes under the table. Each country has its own set.

+-----------+---------+----------------------------------------------------------------------------+
| Country   | Type    | Text                                                                       |
+===========+=========+============================================================================+
| Malaysia  | Warning | The Employment Act formula (s.18A) applies to employees on a monthly rate  |
|           |         | of pay in Peninsular Malaysia and Labuan, whatever the salary. In Sabah    |
|           |         | and Sarawak, check the local labour law. This uses the same method.        |
+-----------+---------+----------------------------------------------------------------------------+
| Malaysia  | Note    | Months before the last one show only the difference between the new and    |
|           |         | old salary, from the date the new salary starts. The last month shows the  |
|           |         | full month at the new salary.                                              |
+-----------+---------+----------------------------------------------------------------------------+
| Malaysia  | Note    | Each amount is rounded to the nearest sen, and the total is the sum of the |
|           |         | rounded lines.                                                             |
+-----------+---------+----------------------------------------------------------------------------+
| Malaysia  | Note    | These are wages only. Statutory contributions (EPF, SOCSO, EIS or CPF) are |
|           |         | not calculated here. Check the official rules.                             |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Warning | MOM does not publish an example for a salary change. This applies the      |
|           |         | incomplete month formula to each period.                                   |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | Months before the last one show only the difference between the new and    |
|           |         | old salary, from the date the new salary starts. The last month shows the  |
|           |         | full month at the new salary.                                              |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | Working days are counted from the calendar: Sunday is the rest day, and a  |
|           |         | half-day Saturday counts as 0.5. If MOM's working days table for the month |
|           |         | differs, the result will differ too.                                       |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | These are wages only. Statutory contributions (EPF, SOCSO, EIS or CPF) are |
|           |         | not calculated here. Check the official rules.                             |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Note    | MOM does not state a rounding rule here. Amounts are rounded to the        |
|           |         | nearest cent. If the MOM calculator differs by a cent, trust MOM.          |
+-----------+---------+----------------------------------------------------------------------------+

What the tile does not cover
----------------------------

The tile works out salary only. These are not included:

-  **Annual salaries.** Enter monthly amounts. Divide an annual salary by 12 first.
-  **Allowances and bonuses.** Only the salaries you enter are used.
-  **Statutory contributions.** EPF, SOCSO, EIS and CPF are not calculated. In Malaysia, PCB is not
   calculated either.
-  **Unpaid leave and other adjustments.** Work these out separately, for example with the **Unpaid
   leave** tile.
-  **More than one salary change.** Calquro handles one change at a time. If the salary changed
   twice, work out each change separately and add the totals yourself.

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
