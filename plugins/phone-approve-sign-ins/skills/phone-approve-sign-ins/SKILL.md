---
name: phone-approve-sign-ins
description: >-
  Use this whenever a bot needs a person to approve a sign-in (device code,
  OAuth approval or magic link) for a CLI, connector or service.
---
# Phone-approve sign-ins

Standard for any sign-in that needs a person to approve it: a device code, an OAuth approval or a magic link, for a CLI, connector or service on any machine. The person never types anything and never has to walk to the machine.

## 1. Start the sign-in yourself, on the machine that needs it
- Run the login in a detached session that survives your turn: `tmux new -d -s <name> '<login command>'` or a background shell over ssh. Prefer the device-code form of the login when one exists (for example `grok login --device-auth` / `--device-code`).
- Never open a macOS Terminal window with osascript. It stalls on the Automation permission prompt and nobody sees it.
- Read the session output (`tmux capture-pane -p -t <name>`) to get the approval URL and the code shown to the user.

## 2. Send the approval link to the person in chat
- Send it as a clickable Markdown link, plus the code they should expect to see on the page, so they can approve from a phone or any browser.
- Optionally also open it in the browser on that machine (`open '<url>'` on a Mac).
- Never ask them to go to the machine when a phone link works, and never ask them to type a code into a terminal.

## 3. Watch for approval and finish on your own
- Start a background watcher (a loop in tmux or a one-shot script with a timeout) that waits for the credential file or a successful status check.
- When approval lands: back up any pause or stop files the outage created (copy to `.bak-<date>`), then disable them by renaming (never delete), run one live test (a tiny no-cost command that proves the sign-in works), and report the result with the time checked.
- If the code expires first, start a fresh login and resend the new link. Don't report "waiting on you" for a dead code.

## 4. Durable fix: keep it from going stale
- After any sign-in, add a keep-warm that refreshes the credential on a schedule at no cost (for example a launchd agent on a Mac or cron on Linux, twice a day, RunAtLoad so it runs after a reboot). It should log only OK/WARN/FAIL and expiry times.
- Add the sign-in to the team's sign-in health check so a lapse is flagged before a job hits it.
- If the credential has a fixed lifetime that a refresh can't extend, say so and note the expiry date in the health check instead.

## Never
- Never print token, code or credential values into files, logs, boards or chat. Sending the approval link itself is fine.
- Never share or symlink one credential store between tools that rotate refresh tokens; keep each store separate and keep each one warm.
- Never switch to a paid API key or an auth override to avoid the sign-in unless the person approved that spend.

## Done when
The live test passes, any pause file is disabled with a backup, the keep-warm is installed and has logged one OK run, and the health check shows OK for that sign-in.
