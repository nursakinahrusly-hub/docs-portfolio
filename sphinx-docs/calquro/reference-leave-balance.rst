Calquro Leave balance reference
===============================

Overview
--------

The **Leave balance** tile works out how many days of annual leave an employee has earned and how
many are left. It is part of Calquro, a free payroll calculator for Malaysia and Singapore.

You enter the dates, the yearly entitlement, the leave taken and the days brought forward. Calquro
shows the balance and the working. Each country has its own method. If the balance is above 0, you
can tap **Use in encashment** to use it in the **Leave encashment** tile. See the :doc:`Leave encashment reference <reference-leave-encashment>`.

Fields
------

Choose **Malaysia** or **Singapore** at the top of the tile, then fill in the fields below.

+------------------------------------------+-----------+------------------------------------------+
| Field                                    | Country   | Description                              |
+==========================================+===========+==========================================+
| Counting from                            | Malaysia  | The joining date, or the start of this   |
|                                          |           | leave year if it is later.               |
+------------------------------------------+-----------+------------------------------------------+
| Counting from                            | Singapore | The joining date, or the anniversary     |
|                                          |           | date that starts the current year of     |
|                                          |           | service.                                 |
+------------------------------------------+-----------+------------------------------------------+
| Calculate up to                          | Both      | The last day to count, for example the   |
|                                          |           | last day of work.                        |
+------------------------------------------+-----------+------------------------------------------+
| Entitlement a year                       | Malaysia  | Choose by total service with the         |
|                                          |           | employer: **8 days (under 2 years of     |
|                                          |           | service)**, **12 days (2 to under 5      |
|                                          |           | years)**, **16 days (5 years or more)**  |
|                                          |           | or **My own number of days**. These are  |
|                                          |           | the legal minimums.                      |
+------------------------------------------+-----------+------------------------------------------+
| Days a year                              | Malaysia  | Shows only when you choose **My own      |
|                                          |           | number of days**. Enter the days a year. |
+------------------------------------------+-----------+------------------------------------------+
| Part months                              | Malaysia  | Choose **Full months only** or **Count   |
|                                          |           | the extra days**.                        |
+------------------------------------------+-----------+------------------------------------------+
| Year of service                          | Singapore | Your year of service starts from the day |
|                                          |           | you start work. The choices run from     |
|                                          |           | **1st year (7 days)** to **8th year and  |
|                                          |           | after (14 days)**, with one more day     |
|                                          |           | each year.                               |
+------------------------------------------+-----------+------------------------------------------+
| Months to exclude for approved unpaid    | Singapore | Optional. MOM says approved unpaid leave |
| leave                                    |           | is excluded. Enter the months to take    |
|                                          |           | off, following your own policy. It       |
|                                          |           | starts at 0.                             |
+------------------------------------------+-----------+------------------------------------------+
| Leave taken (days)                       | Both      | The days already taken. It starts at 0.  |
|                                          |           | A half day can be 0.5.                   |
+------------------------------------------+-----------+------------------------------------------+
| Brought forward (days)                   | Both      | The days carried over from before. It    |
|                                          |           | starts at 0. A half day can be 0.5.      |
+------------------------------------------+-----------+------------------------------------------+

Result and working table
------------------------

The result starts with **Balance on** and the date, for example **Balance on 31 December 2026**, and
the balance in days. If the employee has taken more leave than earned, a line under it reads **More
leave has been taken than earned so far.** Below that is a table with two columns, **Step** and
**Working**. Tap **Copy working** to copy the table as text.

+-----------+---------------------------+----------------------------------------------------------+
| Country   | Step                      | Working                                                  |
+===========+===========================+==========================================================+
| Malaysia  | **Service counted**       | The completed months from the first date to the last     |
|           |                           | date. With **Count the extra days**, the extra days are  |
|           |                           | added as part of a month.                                |
+-----------+---------------------------+----------------------------------------------------------+
| Malaysia  | **Earned**                | Entitlement a year × service counted ÷ 12.               |
+-----------+---------------------------+----------------------------------------------------------+
| Malaysia  | **Balance**               | Earned + brought forward − leave taken.                  |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Service counted**       | The completed months. If you entered months to exclude,  |
|           |                           | the working shows the months taken off and the months    |
|           |                           | left.                                                    |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Pro-rated entitlement** | After 12 months, the full days a year. Before that,      |
|           |                           | months ÷ 12 × days a year, then rounded to whole days.   |
+-----------+---------------------------+----------------------------------------------------------+
| Singapore | **Balance**               | Pro-rated entitlement + brought forward − leave taken.   |
+-----------+---------------------------+----------------------------------------------------------+

In Singapore, the tile shows **Service counted** only when the employee has less than 3 months of
service. The line under the result then reads **Not yet entitled. Annual leave starts after 3 months
of service.**

A completed month runs from a date to the day before the same date in the next month.

If the balance is above 0, a button, **Use in encashment**, opens the **Leave encashment** tile with
the balance already entered.

Messages
--------

Calquro shows a message instead of a result when it cannot work out the balance.

+---------------------------+----------+---------------------------+---------------------------+
| Message                   | Country  | Why you see it            | What to do                |
+===========================+==========+===========================+===========================+
| Choose the dates.         | Both     | **Counting from** or      | Choose both dates.        |
|                           |          | **Calculate up to** is    |                           |
|                           |          | empty. This is a hint,    |                           |
|                           |          | and it shows before you   |                           |
|                           |          | enter anything.           |                           |
+---------------------------+----------+---------------------------+---------------------------+
| The end date cannot be    | Both     | **Calculate up to** is    | Choose an end date on or  |
| before the start date.    |          | before **Counting from**. | after the start date.     |
+---------------------------+----------+---------------------------+---------------------------+
| Enter the days a year.    | Malaysia | You chose **My own number | Enter the days a year.    |
|                           |          | of days**, and **Days a   |                           |
|                           |          | year** is empty or 0.     |                           |
+---------------------------+----------+---------------------------+---------------------------+

Notes below the result
----------------------

+-----------+---------+-----------------------------+------------------------------------+
| Country   | Type    | When                        | Text                               |
+===========+=========+=============================+====================================+
| Malaysia  | Note    | 12 months or more counted   | Only 12 months are counted for one |
|           |         |                             | leave year. Start from the         |
|           |         |                             | beginning of the current leave     |
|           |         |                             | year.                              |
+-----------+---------+-----------------------------+------------------------------------+
| Malaysia  | Warning | Always                      | Check your records and contract.   |
|           |         |                             | Your company may give more than    |
|           |         |                             | the legal minimum, and pro-rata    |
|           |         |                             | rules for the first year and       |
|           |         |                             | carry-forward follow your policy.  |
+-----------+---------+-----------------------------+------------------------------------+
| Singapore | Note    | Always                      | MOM formula: completed months ÷ 12 |
|           |         |                             | × days a year. A fraction under    |
|           |         |                             | half a day rounds down. Half a day |
|           |         |                             | or more rounds up to one day. A    |
|           |         |                             | completed month runs from a date   |
|           |         |                             | to the day before the same date    |
|           |         |                             | next month.                        |
+-----------+---------+-----------------------------+------------------------------------+
| Singapore | Warning | Entitled (3 months or more) | Check your records and contract.   |
|           |         |                             | Your company may give more than    |
|           |         |                             | the legal minimum, and pro-rata    |
|           |         |                             | rules for the first year and       |
|           |         |                             | carry-forward follow your policy.  |
+-----------+---------+-----------------------------+------------------------------------+

What the tile does not cover
----------------------------

The tile works out the legal minimum balance. These are not included:

-  **More generous policies.** Your company may give more than the legal minimum.
-  **First-year and carry-forward rules.** These follow your own policy.
-  **Public holidays and other leave types.** Only annual leave is counted.
-  **Pay.** To turn the balance into an amount, use the **Leave encashment** tile.

The result is an estimate. Check it against your leave records and contract.

Sources
-------

The tile shows these official sources under the result. Calquro's rules were last checked on 18
December 2026.

-  Malaysia: `Employment Act 1955
   (JTKSM) <https://jtksm.mohr.gov.my/sites/default/files/2023-11/Akta%20Kerja%201955%20%28Akta%20265%29.pdf>`__
-  Singapore: `MOM: annual leave eligibility and
   entitlement <https://www.mom.gov.sg/employment-practices/leave/annual-leave/eligibility-and-entitlement>`__
-  Singapore: `MOM: termination with
   notice <https://www.mom.gov.sg/employment-practices/termination-of-employment/termination-with-notice>`__
