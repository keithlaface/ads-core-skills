# ads-core-skills

Client-safe Grok Bot skills from Arcem Digital Solutions, published as one marketplace with 32 separate plugins (one skill each) so a team can turn individual skills on or off.

| Skill | Plugin | What it does |
|---|---|---|
| Research Prompt Habits | `research-prompt-habits` | Write sharper research briefs and deep-research asks, with scope, sources and output spelled out. |
| Fact-Check Before You Answer | `fact-check-before-you-answer` | Check facts, laws, numbers, dates and prices before stating them in chat or on a call. |
| Prove It Live Before You Act | `prove-it-live-before-you-act` | Live-check outside-world facts before drafting, sending, chasing, escalating or alerting the owner. |
| Verify Before Asking the Owner to Act | `verify-before-you-ask-the-owner` | Confirm an action (code, sign-in approval, click, account switch) is really needed before asking the owner to do it. |
| Verify Click-Paths Before Sharing Them | `ui-path-live-verify` | Check a product's click-path or "paste here" instruction live before giving it to the owner or team. |
| Write and Speak in Plain Language | `speak-like-a-person` | Plain, natural wording for replies, summaries, status updates, drafts and voice calls. |
| Hand Off Work and Run It in Parallel | `hand-off-and-parallelize` | Move long work to background helpers so the bot you are talking to stays responsive. |
| Save Credits on Routing and Routines | `minimize-credits` | Keep credit use low when routing work, messaging bots, running browser work or setting up routines. |
| Decisions: One Question at a Time | `decision-run-one-question-at-a-time` | Walk the owner through pending decisions, approvals and backlog items one question at a time. |
| Check Whether an Email Reply Was Already Sent | `reply-sent-check` | Before surfacing an email reply item, check whether the reply already went out. |
| Grill Me: Stress-Test an Idea | `grill-me` | When the owner asks to be grilled, poke holes in their idea and stress-test it. |
| Launched Means Routines Are Running | `launch-means-routines-are-running` | Only call a project, site or standing goal live once its routines are actually running. |
| Business Proposal Writing | `business-proposal-writing` | Turn a new business idea, product or service into one vetted proposal for the owner to decide on. |
| Attorney Prep: Consulting and Digital Products | `lawyer-prep-consulting-and-digital-products` | Prepare questions for an attorney before launching, pricing or selling consulting services or digital products, or sending client terms. |
| Attorney Prep: Real Estate | `lawyer-prep-real-estate` | Prepare questions for an attorney on real estate work: rentals, deals, financing, renovations, entities and insurance. |
| Monthly Cash Position Readback | `cfo-cash-readback` | Answer where the money stands with a monthly cash readback, and flag anything that looks wrong in the books. |
| Subscription Waste Sweep | `subscription-waste-sweep` | Find unused, duplicate or wasteful subscriptions across personal and business accounts. |
| Vendor Chase: Live-Check First | `vendor-chase-live-verify` | Live-check a vendor's record before drafting or sending a chase that claims their record is wrong. |
| New Tools and AI Advice: Adopt or Skip | `ai-tech-adopt-or-skip` | Decide whether to adopt, wait on or skip a tool or AI tip, and sort a feed of takes into keep, watch or ignore. |
| Ship-Quality Builds by Default | `ship-quality-by-default` | Quality bar for any app, game, website, UI or tool build, and for briefs written for a coding agent. |
| Coding: Verify the Change Works Before Done | `coding-verify-before-done` | Prove a feature, bugfix, UI, CLI or service change works by running it before calling it done. |
| Recommend a Next Step for Every Open Item | `seal-then-recommend-unlocks` | When finishing an analysis or listing open items, attach a draft recommendation to each one. |
| Lead Gen: Build a Prospect List | `lead-gen-prospecting` | Build a prospect list of small organizations that fit the ideal customer, from public sources. |
| Lead Gen: Tier Prospects A/B/C/D | `lead-gen-account-tiering` | Score a prospect list into A/B/C/D tiers so warm, unworked accounts come first. |
| Lead Gen: Account Research | `lead-gen-account-research` | Gather a few sourced facts and a why-now line for an account before drafting outreach. |
| Lead Gen: Cold Email | `lead-gen-cold-email` | Write short, plain-text first-touch and follow-up cold emails with one soft ask; drafts only until approved. |
| Lead Gen: Outreach Approval Batches | `lead-gen-draft-outreach` | Turn a researched segment into one approval batch with recipient, source, why-now line and draft per contact. |
| Lead Gen: Triage Prospect Replies | `lead-gen-lead-triage` | When a prospect replies, stop their sequence, sort the reply and draft the next step for approval. |
| Lead Gen: Daily Briefing | `lead-gen-daily-briefing` | Morning lead-gen update: yesterday's drafts, batches awaiting approval, replies and bounces, checked live. |
| No Surprise Pop-Ups on the Mac | `no-surprise-mac-pop-ups` | Run commands, background jobs and routines on the owner's Mac without surprise dialogs or windows. |
| Phone-Approved Sign-Ins | `phone-approve-sign-ins` | Handle device-code, OAuth or magic-link sign-ins that a person must approve on their phone. |
| Computer Fleet Uptime and Escalation | `fleet-uptime-and-escalation` | Keep a small fleet of computers up (sleep, reachability, reboots, outages) and decide when to escalate. |

Each plugin lives in `plugins/<skill>/` with its manifest at `plugins/<skill>/.cursor-plugin/plugin.json` and its skill at `plugins/<skill>/skills/<skill>/SKILL.md`.
