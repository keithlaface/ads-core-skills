---
name: reply-sent-check
description: >-
  Use this before showing, handing off or asking the owner about any email reply
  item (draft packs, briefings or decision runs).
---
# Reply sent-check

A draft pack, briefing, board or earlier sweep says what *was* waiting. The owner may have replied since, from any of their inboxes. Never show or ask about a reply item until this check runs, in the same turn.

## Inboxes (all of them, every time)
Keep a list of every inbox the owner can reply from (a short label plus the mail connector for each), in memory or in the team's notes. Check every one on that list, every time. If there is no list yet, stop and ask for it once rather than guessing.

## Steps
1. For each reply item, note the correspondent's address and the time of their last inbound message (from the thread, not from the pack).
2. In each inbox on the list, search Sent mail for messages to that address since their last inbound message, for example `in:sent to:<their address> newer_than:3d` (widen the window to cover the last inbound). If the item has a thread in that inbox, also read the thread.
3. The owner's message newer than the last inbound in any inbox means done: mark the item `sent:<inbox>@<h:mm>` and drop it. Don't show it, don't ask.
4. Otherwise mark it `clear:<label1>,<label2>,…@<h:mm>`, naming every inbox label from the list, with the time you checked. A first-touch outbound with no thread is `new`.
5. Put the result in the item's `sent_check` column of the queue table (`item | system | checked_at | evidence | still_open | why_owner | sent_check`) and include that table in any handoff.
6. Whoever receives the handoff (parent bot, front-door bot, decision run) checks the table again before asking the owner anything. Don't ask about a reply or send row that has no sent_check, skipped an inbox, shows a `sent:` result, or was checked more than 60 minutes ago. If the check is stale, redo steps 2 to 4; don't trust the sender's table.

## Anti-patterns
- Checking only the item that looked suspicious. Every reply item gets checked.
- Checking only the inbox the draft was written in. The owner often replies from a different address.
- Passing a handoff along without re-checking the table.

Parent: [Prove it live before you act](sand-workflow:prove-it-live-before-you-act) · used by [Decision run: one question at a time](sand-workflow:decision-run-one-question-at-a-time) step 0.
