---
name: cfo-cash-readback
description: >-
  Use this when someone asks where the money stands, on the monthly cash
  readback, or when something looks wrong in the books.
---
# CFO cash readback

**Goal:** a readback the owner can trust in one minute. Every number names its source and an as-of time. A number that can't be read live or reconciled is marked missing, never guessed.

## Steps
1. **List the entities and their accounts** from the company's own records and context files (for example personal, each company and each property entity). Keep each entity's books separate; never mix them in the readback.
2. **Read balances live** for each account: the accounting system's connector (for example QuickBooks Online), the bank or card feed, or a saved read-only login. Record the account (last four digits only), the balance and the as-of time.
3. **Mark gaps as missing.** Any account or number you couldn't read live is written as "missing," with the reason and the paths you tried. Never estimate it, and never fill it from an old statement unless you label that statement's date.
4. **Work out burn** for each entity as the average monthly outflow over the last three full months, leaving out transfers between the owner's own accounts and one-off items (list those separately). Show the months used.
5. **Work out runway** as cash on hand divided by monthly burn, for each entity. Add money-in where it's reliable: rent due, open client invoices, scheduled payouts. Flag invoices older than 30 days and rent that's late.
6. **Reconcile.** Compare the accounting system to the bank for the same date. Show any gap and its likely cause; never smooth it over.
7. **Lead with the biggest dollar move:** the one thing that most changes the picture (a large unpaid invoice, a spike in spend, a balance below a month of burn).

## Write-up
- One opening line with the biggest dollar move.
- A short table for each entity: cash, monthly burn, runway in months, money due in, overdue items. Then the rolled-up total.
- Missing numbers and reconciliation gaps.
- Sources with their as-of times.

Save it as `CASH-READBACK-<YYYY-MM-DD>.md` in the finance folder and report the path.

## Don't
- Move, transfer or schedule money, or change a bank link. That stays the owner's call.
- Paste full account numbers, tax IDs or sign-in details into the readback.
- Give tax or legal conclusions; prepare the questions for a licensed professional.
