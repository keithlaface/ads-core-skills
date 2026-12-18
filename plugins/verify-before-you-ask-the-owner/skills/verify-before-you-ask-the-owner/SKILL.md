---
name: verify-before-you-ask-the-owner
description: >-
  Use this before telling the owner to take any action (enter a code, approve a
  sign-in, tap or click anything, switch accounts, check a screen) to confirm
  the action is really needed.
---
# Verify before you ask the owner

Rule: never ask them to do something the system can already do, or something that is already done.

## Before any ask for an action
This covers entering a code, approving a sign-in or 2FA prompt, tapping or clicking anything, switching accounts, re-entering a password, turning a setting on, or checking a screen.

1. **Live-check the real state first, in the same turn.** Take a screenshot of the browser or desktop, check the account chooser or avatar, read the session or auth status, or call the tool once more. Don't rely on what a subagent, routine, or earlier message assumed.
2. **If it's already satisfied, don't ask.** For example, the account is already signed in, no code was actually requested, or the setting is already on. Carry on with the task and tell them the result.
3. **If the system can do it, do it.** Use a saved Vault or password-manager login, a code from a mailbox you can search, another bot or teammate with access, or a retry of a transient error. See [Prove it live before you act](sand-workflow:prove-it-live-before-you-act).
4. **Only then ask, and ask precisely.** Name the exact screen state you just saw ("Google is showing 'Tap Yes on your phone' with the number 42"), when you checked, and the one thing they need to do. Never relay a code or prompt you haven't seen on screen.
5. **After they act, verify again** before moving on, and say what you confirmed.

## Examples
- A subagent says the browser is "waiting on a code". Screenshot first. If the page is already past sign-in, tell them no code is needed.
- A tool says Messages is "off". Retry once before asking them to turn it on.
- An account shows "not signed out" in the chooser. Try it before asking them to sign in.

Sends, spending, deletes and secrets still need their explicit yes. This rule only stops needless asks; it doesn't remove those gates.
