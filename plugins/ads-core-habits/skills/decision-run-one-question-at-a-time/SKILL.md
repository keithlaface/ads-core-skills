---
name: decision-run-one-question-at-a-time
description: >-
  Use this whenever the owner has two or more pending decisions, slipped items,
  approvals or backlog questions to work through.
---
# Decision run: one question at a time

The user's preferred way to clear decisions: fast, no reading burden, steady momentum. The queue covers pending decisions, slipped items, approvals and backlog questions.

## Step 0: the ask check (hard check)
1. **Write the queue as a table** with the columns `item | system | checked_at (YYYY-MM-DD HH:MM, owner's time zone) | evidence | still_open | why_owner | sent_check | paths_tried`.
2. **Look it up yourself first.** Any row that would have the owner check, confirm, verify or look something up, or that raises an alarm ("is it paid", "possibly unpaid", a status check), needs `paths_tried`. Try every path you have first: a connector, a saved Vault or password-manager login in the box browser, another bot or teammate with access, or one secure login form for the owner to fill once. If one works, log `tried:answered` and bring the answer instead of the question. If none works, log `tried:<path1>,<path2>@h:mm` and name those paths in the question. A blank value blocks the row.
3. **Reply and send rows** also need a `sent_check` from [Reply sent-check](sand-workflow:reply-sent-check) covering every inbox. A row showing the owner already replied is dropped as done.
4. **Run the check on every row.** A row fails if its check is over 15 minutes old (recheck in the same turn), has no evidence, isn't still open, has a reason other than money, delete, send, secret or preference, or matches something the owner already answered (keep those answers in a short answered-questions list in memory or a file).
5. **Ask only the rows that pass.**
6. **After each answer,** append it to that answered-questions list as `- [keywords] answer (date)` so nobody asks it again.

## Before you start
1. Build the queue from live sources, never from a stale to-do, board, status file, summary or earlier sweep. A list someone else compiled, or one you built minutes ago, is only a lead.
2. Live-check each item against today's system in this same turn ([Fact-check before you answer](sand-workflow:fact-check-before-you-answer), Lists section). That means all three of these:
   - **Still open:** not already done, paid, merged, sent or closed. For a bill, look at the account or the payment confirmation, not the board row.
   - **Still relevant:** nothing newer replaced it. Look at what is running now and the newest commits, files or messages. If the system was reset, rebuilt, renamed or moved after the item's newest evidence, the item is stale until you prove otherwise.
   - **Still the owner's call:** nobody has decided it, and it isn't something you or the owning bot may decide.
   Drop or quietly fix anything that fails. Checking only that a branch is unmerged or a task is unticked is not a live check.
3. Do anything you may decide yourself; it never becomes a question. Only money movement, deletes, sends, secrets and real preferences reach the owner. Routine calls like bookkeeping categories belong to the owning bot.
4. Order the questions so related ones sit together, quickest and highest-value first.
5. If you show the whole queue up front, say when you checked it ("Checked 11:32 AM ET") and mark any row you couldn't reach as not rechecked. The user would rather wait than get wrong information.

## Each question
1. One or two plain sentences of context in a text message: what it is, the real numbers (prices, amounts, counts, PR numbers, dates), what each choice does, any unverified risk, and what you checked and when ("I checked the build machine at 2:15 AM").
2. Then a widget with one question and two to four options, real numbers in the labels, your recommendation marked primary, a written answer allowed, and no "Other" option.
3. Any purchase carries a live, cited price, and you checked for a free alternative first.
4. Every fact, date and number was checked this turn ([Fact-check before you answer](sand-workflow:fact-check-before-you-answer)).

## On each answer
1. Confirm it in one line.
2. Act right away when it's safe and the answer authorizes it (merge, close, or route to the owning bot with Goal, Done when and Blockers), quoting the owner's own words and timestamp in the handoff.
3. An answer typed in chat counts, including shorthand like "B"; correct anything already routed.
4. If the owner says an item looks stale, believe them: withdraw it, recheck the rest of the queue the same way before asking anything else, and don't make them catch it twice.
5. If the owner broadens a permission ("bots can decide stuff like that"), save it to memory and stop asking that kind of question.
6. Move straight to the next question in the same turn. Don't wait on slow work; report results as they come back.

## Finish
When the queue is empty, write one short wrap-up: what was done, what is running and with whom, and what still needs only the owner.
