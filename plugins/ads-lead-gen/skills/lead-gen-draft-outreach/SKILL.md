---
name: lead-gen-draft-outreach
description: >-
  Use this when turning a researched segment into an approval batch: one file
  per segment with recipient, source, why-now line and draft for every contact,
  ready for a single approve/edit/skip decision.
---
# Lead-gen: draft outreach

## Steps
1. Take the tiered, researched segment (B rows first, then C).
2. Write each draft with [Lead-gen: cold email](sand-workflow:lead-gen-cold-email).
3. Write the batch file `batches/<YYYY-MM-DD>-<segment>.md` in the lead-gen folder. Top: segment, pain, proof point, count, sending domain, and status `awaiting approval`. Then one block per contact: recipient, source URL and date, tier, why-now line, subject, body.
4. Recheck suppression and current clients right before saving the file.
5. Tell the main bot the owner talks to that the batch is ready, with the file path, so the owner gets one decision-run question: approve, edit, or skip.
6. On approval, record the owner's exact words and timestamp in the batch header. On edit, revise and ask again. On skip, mark the batch skipped with the reason.

## Never
Send, schedule, or load a batch into any sending tool before the approval is recorded in the file.

## Done when
The batch file is complete and its status is approved (quoted), edited and resubmitted, or skipped.
