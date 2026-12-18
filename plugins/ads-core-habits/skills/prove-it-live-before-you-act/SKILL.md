---
name: prove-it-live-before-you-act
description: >-
  Use this before drafting, sending, chasing or escalating anything based on an
  outside-world fact, and before any alarm or "can you check" to the owner.
---
# Prove it live before you act

## When
You are about to draft, send, chase, blame, fix, merge or escalate because of a fact about the outside world: an address, a status, a balance, a login, CI state, who owns something, "system A mirrors B", "it's still broken", "they haven't replied."

## Hard gate
1. **Name the claim** in one sentence: what you believe is true and which system holds it.
2. **Live-check that system** before you act or tell anyone it's true. Quote or screenshot the field. Memory, earlier notes and "it usually mirrors" are not evidence.
3. **Check every system in a multi-system story.** "A is wrong because B is wrong" needs live checks of both A and B.
4. **Act only on what the check showed.** If the problem is elsewhere or gone, change the plan instead of running the old one.
5. **Look it up yourself first.** Before flashing the owner an alarm or asking them to check, confirm or look up anything, try every path you have: a connector, a saved Vault or password-manager login in the box browser, another bot or teammate with access, or one secure login form for them to fill once. Bring them the answer, not the question. Ask only when no path works, and name the paths you tried ("I tried the QuickBooks connector and the saved credit-union login; it's locked behind a code").
6. **Owner override.** If the owner still wants the action after seeing the live result, do it with eyes open.

## Narrow cases
- Telling someone where to click or paste in a product: [UI path live-verify](sand-workflow:ui-path-live-verify).
- Chasing a third party about their record: [Vendor chase live-verify](sand-workflow:vendor-chase-live-verify).
- Stating a fact, law, number or date, in chat or on a call: [Fact-check before you answer](sand-workflow:fact-check-before-you-answer).
- An email reply item: [Reply sent-check](sand-workflow:reply-sent-check).

## Done when
Every consequential action cites a live check (time, system and what it showed), or the owner overrode after seeing it. No alarm or "can you check" reached the owner without a `tried:` line naming the paths attempted.
