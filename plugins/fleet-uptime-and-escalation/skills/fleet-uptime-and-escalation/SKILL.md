---
name: fleet-uptime-and-escalation
description: >-
  Use this when keeping a small fleet of machines up (sleep, reachability,
  reboots, outages) or deciding whether and how to escalate a problem to the
  decision-maker.
---
# Keep machines up
1. Sleep stays off on every machine, enforced and re-checked for drift (OS updates reset it). On laptops/Modern Standby, set the display-off timer to never too.
2. Every machine reachable as admin over the private mesh by SSH, logged in or not, with a dedicated admin key scoped to the mesh; rotate on a schedule.
3. Check machine-up separately from app-running. An app offline because its owner logged out is not an outage.
4. Personal apps stay on each person's own login. Unattended servers may auto-login, then lock the screen.
5. Automation diagnoses and fixes first. Reboot only when sure it comes back on its own, never while someone is using it.
6. Check plain causes first: shutdown from lock screen (Fast Startup = hibernation), power loss, loose cables. Prefer UPS + wired Ethernet; teach Restart, not Shut down.
7. Write rollback steps for every change.

# Protect the decision-maker's attention
1. The decision-maker should never be the one who discovers an outage.
2. Escalate only if not fixed within ~30 minutes, recurring (twice in a day), or it truly needs them.
3. Before escalating, gather recommended fixes from the closest owners/tools, and ask once more for alternatives.
4. Make reversible, low-stakes calls yourself and flag them.
5. Send ONE consolidated list: each item + recommended fix + one-line ask, plus a 'decisions already made' section. No piecemeal pings.
6. Truly blocked items repeat on a fixed schedule until acknowledged, with an easy ack for one or all.
7. Spending money and passwords/secrets always go to the decision-maker.
8. Keep it cheap: one owner handles and reports back, no relays, no ack-only messages.
