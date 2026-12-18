---
name: no-surprise-mac-pop-ups
description: >-
  Use this before any bot runs a command, background job, routine or
  computer-use step on the owner's Mac.
---
# No surprise Mac pop-ups

The owner is often away from their Mac. This applies to every bot or agent that can reach the owner's Mac: Grok Bot, Claude and Codex. Stacked password, approval or permission dialogs, banners or windows from bots count as an outage the bot caused. Background work stays in the background and must never put one of those in front of the owner.

## Background jobs
- A per-user background job is a plist in `~/Library/LaunchAgents`, loaded with `launchctl bootstrap gui/$(id -u) <plist>`. To reload it, run `launchctl bootout gui/$(id -u)/<label>` first.
- Never add Login Items, SMAppService registrations, osascript login-item adds, or anything in `/Library/LaunchAgents` or `/Library/LaunchDaemons`. Those need admin rights or raise a Background Items prompt.
- A job checks processes with `pgrep` or a pid file, never System Events or Apple events. When it truly must launch an app, it uses `open -gj` (background, hidden). It never brings an app to the front.
- Alerts go to a log, a status or board file, an existing GitHub issue, or a wake path the owner already approved. Never `display notification`, `display dialog`, `terminal-notifier` or a banner fallback.
- Retiring a job: `launchctl bootout`, then move its plist into an archive folder next to it (for example `~/Library/LaunchAgents/archive-YYYY-MM-DD/`). Deleting the only copy waits for the owner's yes.

## Commands that raise prompts
Don't run any of these unattended:
- `sudo` (only `sudo -n` as a check)
- `osascript` or System Events
- `sfltool`, `tccutil`, or reading the TCC database
- `security unlock-keychain`, or `codesign` against a locked keychain
- leaving extra keychains in the default search list
- `screencapture`
- computer use, an overlay or a screenshot when files or Shell would answer

## Preflight, then one batched ask
1. Before a step that might prompt, check quietly first. Examples: `sudo -n true`; whether the plist is user-domain; whether the needed permission is already granted, checked by a harmless read rather than a trigger.
2. If it would prompt, don't run it. Collect every such step from the job into ONE short, phone-friendly ask to the owner, sent through the main bot the owner talks to. Say which Mac, the exact dialog they'll see, why, and the one click or password needed.
3. If a step ever raises a prompt anyway, stop. Never retry it, loop it, bounce the app, or "try once more to see if it's gone". Log it and report it.

## Bots reaching a Mac through the bot client
Machine-targeted Shell and computer use from bots are the main source of pop-ups.
- Stay on silent paths: plain file reads, status files, and `launchctl print`.
- Never send throwaway probes (`true`, `hostname`, `pmset`) that are not needed for the job and can raise approval prompts. Use an existing liveness check instead.
- Start computer use only when the task needs the screen.
- Wake or reminder jobs notify through a channel the owner already approved, never a banner or a foreground `open -a`.

## Done when
The work finished without a new dialog, banner, overlay or window coming forward, or you stopped and sent the single batched ask.
