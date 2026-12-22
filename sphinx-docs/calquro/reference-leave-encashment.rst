Calquro Leave encashment reference
==================================

Overview
--------

The **Leave encashment** tile works out the pay for unused leave days. It is part of Calquro, a free
payroll calculator for Malaysia and Singapore.

You enter the salary and the number of days to encash, and Calquro shows the daily rate, the amount
and the working. If you do not know how many days, you can work them out first with the **Leave
balance** tile. See the :doc:`Leave balance reference <reference-leave-balance>`.

Fields
------

Choose **Malaysia** or **Singapore** at the top of the tile, then fill in the fields below.

+--------------------------------+-----------+------------------------------------------+
| Field                          | Country   | Description                              |
+================================+===========+==========================================+
| Monthly salary (RM)            | Malaysia  | The monthly salary.                      |
+--------------------------------+-----------+------------------------------------------+
| Monthly gross rate of pay (S$) | Singapore | Basic pay plus contractual allowances.   |
|                                |           | Leave out overtime, bonus, AWS,          |
|                                |           | reimbursements, productivity incentive,  |
|                                |           | and travel, food and housing allowances. |
+--------------------------------+-----------+------------------------------------------+
| Days required to work a week   | Singapore | Choose **5 days (Mon to Fri)**, **5.5    |
|                                |           | days (Mon to Fri, half-day Saturday)**   |
|                                |           | or **6 days (Mon to Sat)**. Sunday is    |
|                                |           | the rest day. The choices are the same   |
|                                |           | as in the Ministry of Manpower (MOM)     |
|                                |           | working days table.                      |
+--------------------------------+-----------+------------------------------------------+
| Days to encash                 | Both      | Take the number from your leave record.  |
|                                |           | Decimals are fine, for example 2.5. If   |
|                                |           | you tapped **Use in encashment** in the  |
|                                |           | **Leave balance** tile, the field        |
|                                |           | already holds that balance.              |
+--------------------------------+-----------+------------------------------------------+

Under the fields, a link reads **Not sure how many days? Use the leave balance.** It opens the
**Leave balance** tile.

Result and working table
------------------------

The result starts with **Leave encashment**, the amount to pay. Under it, a line such as **for 2.5
day(s)** shows the days. Below that is a table with two columns, **Step** and **Working**. Tap
**Copy working** to copy the table as text.

+-----------+----------------------+---------------------------------------------------------------+
| Country   | Step                 | Working                                                       |
+===========+======================+===============================================================+
| Malaysia  | **Daily rate**       | Monthly salary ÷ 26.                                          |
+-----------+----------------------+---------------------------------------------------------------+
| Malaysia  | **Leave encashment** | Monthly salary × days to encash ÷ 26.                         |
+-----------+----------------------+---------------------------------------------------------------+
| Singapore | **Daily rate**       | 12 × monthly gross rate of pay ÷ (52 × days required a week). |
+-----------+----------------------+---------------------------------------------------------------+
| Singapore | **Leave encashment** | 12 × monthly gross rate of pay × days to encash ÷ (52 × days  |
|           |                      | required a week).                                             |
+-----------+----------------------+---------------------------------------------------------------+

Calquro rounds only the final amount to the nearest sen (Malaysia) or cent (Singapore). The **Daily
rate** is shown rounded.

Messages
--------

Calquro shows a message instead of a result when it cannot work out the amount.

+--------------------------------+--------------------------------+--------------------------------+
| Message                        | Why you see it                 | What to do                     |
+================================+================================+================================+
| Enter the monthly salary to    | The salary or gross rate of    | Enter the amount.              |
| see the result.                | pay is empty. This is a hint,  |                                |
|                                | and it shows before you enter  |                                |
|                                | anything.                      |                                |
+--------------------------------+--------------------------------+--------------------------------+
| Enter the number of days.      | **Days to encash** is empty, 0 | Enter a number of days above   |
|                                | or below 0.                    | 0.                             |
+--------------------------------+--------------------------------+--------------------------------+

Notes below the result
----------------------

+-----------+---------+----------------------------------------------------------------------------+
| Country   | Type    | Text                                                                       |
+===========+=========+============================================================================+
| Both      | Note    | The days come from your own leave record. Only the final amount is rounded |
|           |         | to the nearest sen.                                                        |
+-----------+---------+----------------------------------------------------------------------------+
| Malaysia  | Warning | Common practice, not a promise. Your contract may give more. Check EPF and |
|           |         | PERKESO for how the payment is treated for contributions.                  |
+-----------+---------+----------------------------------------------------------------------------+
| Singapore | Warning | MOM: if employment ends for any reason other than misconduct, unused       |
|           |         | annual leave is paid at the gross rate of pay based on the last drawn      |
|           |         | salary. For misconduct, unused leave is forfeited. For resignation, check  |
|           |         | the contract or MOM.                                                       |
+-----------+---------+----------------------------------------------------------------------------+

What the tile does not cover
----------------------------

The tile works out one amount. These are not included:

-  **Leave days.** Calquro does not know the employee's balance. Take the days from your leave
   record or the **Leave balance** tile.
-  **Statutory contributions.** EPF, SOCSO, EIS and CPF are not calculated. In Malaysia, PCB is not
   calculated either.
-  **Your contract.** The contract may give more than the common practice that Calquro uses.

The result is an estimate. Check it against your payroll system and, for Singapore, against the MOM
calculator.

Sources
-------

The tile shows these official sources under the result. Calquro's rules were last checked on 18
December 2026.

-  Malaysia: `Employment Act 1955
   (JTKSM) <https://jtksm.mohr.gov.my/sites/default/files/2023-11/Akta%20Kerja%201955%20%28Akta%20265%29.pdf>`__
-  Singapore: `MOM: monthly and daily
   salary <https://www.mom.gov.sg/employment-practices/salary/monthly-and-daily-salary>`__
-  Singapore: `MOM: termination with
   notice <https://www.mom.gov.sg/employment-practices/termination-of-employment/termination-with-notice>`__
