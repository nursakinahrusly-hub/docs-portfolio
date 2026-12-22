# Kira-Kira UX writing: error messages, empty states and buttons

This document reviews the words in Kira-Kira: the error messages, the empty screens and the button labels. For each one, it shows the text in the app, the text I propose, and the reason. The current texts were checked against the app on 16 December 2026.

## Who reads these messages

People use Kira-Kira to record their own expenses and check their money, so they need to be focused and careful. Kira-Kira is not for entering transactions in a rush. For example, if you plan to buy groceries, add the expense category first if you do not have one yet. When you get home, check your receipt and enter the total.

## Principles

1. An error message tells the user what to do next. When there is nothing the user can do on screen, it says clearly what happened.
2. Keep a message that already works. Change it only when it is unclear.
3. Use the same word for the same action. **Delete** removes something for good. **Remove from list** takes an item off a list but keeps the payments already recorded.

## Error messages

| When it appears | In the app now | Proposed | Why |
|---|---|---|---|
| You tap **Save** and the amount is 0 or empty | Enter an amount greater than 0. | Amount needs to be greater than 0. Enter a new amount. | Says what is wrong, then what to do. |
| You tap **Save** and no date is chosen | Pick a date first. | Please select a date. | "Select" matches the date field the user sees. |
| You delete a category that still has transactions | This category is in use. Move or delete its transactions and fixed expenses first. | No change | It says what happened and what to do. |
| You tap **Copy all transactions (CSV)** and the browser blocks the copy | Your browser blocked the copy. | No change | The app cannot know why the browser blocked it, so it cannot give a reliable next step. |
| You paste or import something that is not a backup | This is not a Kira-Kira backup. | No change | It says what is wrong. The user knows to check what they pasted or chose. |
| You tap **Restore** with nothing pasted | Paste your backup first. | No change | It says what to do. |
| Your storage is full | Storage is full. Delete some old data first. | No change | It says what happened and what to do. |

## Empty screens

An empty screen should invite the user to do something. I kept all three texts because each one says what to add and where.

| Where | In the app now | Proposed | Why |
|---|---|---|---|
| **Home**, **Fixed expenses**, nothing added yet | Nothing here yet. Add the things you pay every month, like rent, a loan or your bills. | No change | It gives examples and has a button: **Set up fixed expenses**. |
| **Home**, **Income**, nothing added yet | No income yet this month. Add it with the + button, or work out your net pay in the Salary tab. | No change | It gives two ways to add income. |
| **Savings**, no goals yet | No savings goals yet. For example: emergency fund, house deposit. | No change | The examples show the user what a goal can be. |

## Button labels

| Where | In the app now | Proposed | Why |
|---|---|---|---|
| Delete a transaction | Delete transaction | No change | It names what will be deleted. |
| Delete a category | Delete category | No change | It names what will be deleted. |
| Delete a savings goal | Delete | Delete goal | The other delete buttons name the item, so this one should too. |
| Delete a debt | Delete | Delete debt | Same reason. |
| Take a fixed expense off the list | Remove from list | No change | The payments you recorded stay. **Delete** would suggest they are gone. |