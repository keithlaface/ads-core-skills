---
name: minimize-credits
description: >-
  Use this on any turn that routes work, messages another bot, starts a group
  chat, runs browser or desktop work, or sets up a routine.
---
# Minimize credits

## When
Any turn that routes work, messages another bot, starts a group chat, runs browser or desktop work, or sets up a routine.

**Hard limit:** saving credits never comes at the cost of the user's convenience or the quality of the work. Never push a task onto the user, add steps for them, slow them down, or ship weaker work to save credits. When saving would cost them either one, spend the credits. Trim only the waste nobody would miss.

Every bot turn costs Grok Bot credits. That includes bot-to-bot messages and Claude or Codex replies sent through Grok Bot.

- By default, one bot tells one owner, and the owner reports straight back. Don't relay through middlemen or send acknowledgement-only messages, and mark FYIs priority:false so they don't wake anyone.
- Don't use group chats for everyday work. A rare big decision gets one round, with one reply from each bot, and then the room goes quiet.
- Coordinate through shared files (a shared status file or board). Reading and writing them wakes no one.
- Send heavy work to the Claude Code or Codex CLIs, which run on their own plans, or to another free path. Browser and desktop work costs the most, so use it last.
- Leave idle bots asleep unless they're called. Pause routines that aren't earning their keep, and keep routine runs short and quiet.
- Keep replies short.
- When a request will be expensive, give a one-line cost heads-up and offer the cheaper option, but never stall the work waiting for an answer the user wouldn't want to be asked.

## Bot-to-bot: one brief, one report

Bot-to-bot messages are often the largest share of usage, so every handoff to another bot is **one complete brief** and gets **one report back**.

- The brief says the goal, what done looks like, the files or links involved, and for builds the Ship quality bar.
- No acknowledgements, FYIs, thank-yous or clarifying back-and-forth. If something is unclear, the receiver makes the reasonable call and says so in its report.
- Batch status updates. Set priority only when the receiver must act.
- Coding agents (Claude Code, Codex) get the full brief up front so they never have to ask, and they report back once when done.

**Good (example):** "Build the stale-board alert in <repo>. Done when it runs every 2 hours, opens one issue when the board file is more than 26 hours old, closes it when fresh, and both paths are tested. Files: <workflow path>, <script>. Ship quality by default. Report back once with the PR link and both test runs."

**Bad (example):** "Can you look at the board thing?" followed by "Sure, which repo?", "That one, thanks!", "Got it, working on it." That's four paid turns before any work starts.
