---
name: ship-quality-by-default
description: >-
  Use this on any build (app, game, website, UI or tool) and whenever writing a
  brief for a coding agent.
---
# Ship quality by default

The person should never have to ask for quality, taste, creativity, or the right tools. Every build starts from this bar unless they say otherwise.

## The bar
Build it as if a top studio was paid to make it and it ships to the App Store (or live on the web) next week. "It works" is not done; done means it looks and feels like a product people would pay for.

- Apple platforms: native SwiftUI, Apple Human Interface Guidelines, SF Symbols, system type and materials, smooth motion, haptics where they fit, dark mode, Dynamic Type, VoiceOver labels, app icon, launch screen. Use Game Center, widgets, and other platform features when they fit.
- Web: modern, responsive, fast, mobile first; deliberate type, spacing, and color system; real loading, empty, and error states; accessible.
- Games: correct rules (look them up), clear attractive art, satisfying feedback (motion, sound, haptics), start screen, scoring, settings, how-to-play.

## Creativity and identity
Generic is a failure. Every product gets its own point of view: name, visual theme, color story, and an original app icon designed with the same care as the app (no stock glyph on a gradient, no clip art, no default template). Explore at least three distinct icon and theme directions.

## Before code
1. Decide what it is (iPhone app, Mac app, website, CLI) and pick the matching stack. Don't default to a quick web page when an app was pictured.
2. Study two or three best-in-class examples of the same kind of product.
3. Write a short DESIGN.md in the repo (audience, look and feel, color, type, layout, motion, sound, icon directions) and build to it.
   Build DESIGN.md in two passes (Anthropic `frontend-design`):
   - **Pass 1, a compact token system.** Color: the core base palette as 4–6 named hex values. Type: the typefaces and their roles. Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare, with alignment guidance. Principles: what makes this product unique.
   - **Pass 2, review against the brief before writing code.** If any part of the plan reads like the generic default you would produce for any similar product rather than a choice made for this brief, revise that part and write down what changed and why. Start code only after that review, and build to the revised plan.
   - This plan feeds the three icon and theme directions above; it doesn't replace them or the person's first checkpoint, where they pick a direction. On Apple platforms the tokens follow the Human Interface Guidelines: system type and materials, semantic colors, dark mode and Dynamic Type, with named hex values for the brand palette.
4. Check available skills, plugins, MCP tools, and libraries and use the ones that fit (design, verification, testing, assets). Never wait to be told their names.

## While building
- No placeholder look in the final result: no default gray-and-blue, no emoji standing in for art, no lorem ipsum, no unstyled lists.
- Make tasteful calls yourself; ask only about money, deleting, sending, or a secret only the person has.

## Read, then edit, then test
When you edit code, list the files that change needs and read them in one pass, then make the edits, then run the focused tests for the change. This batches the work so you don't loop through read, edit, and re-read. It does not replace the checks required before calling it done: still run the full required checks, including running the artifact for real (simulator, device build, or browser), taking screenshots, and doing the polish pass.

## Writing a project's AGENTS.md
This section is guidance for writing or updating a per-repo AGENTS.md (or CLAUDE.md). It is not a request to edit every repo. Project files add to this quality bar; they never relax it, including the read-then-edit-then-test flow and the checks required before calling it done.

When you write these rules, make them exact and usable:
- Name exact commands and where to run them: for example, "From services/api run pytest tests/<affected>.py while iterating; before finishing run pytest tests/ and ruff check ."
- For generated files, name the path and the regenerate command instead of "don't edit generated code."
- State boundaries as concrete rules: for example, "packages/core must not import from packages/ui. Shared code belongs in packages/core."
- Point to one canonical example: for example, "New HTTP handlers follow services/api/routes/users.py."
- Define test depth by change size: run the focused test while iterating, the package tests and lint before finishing, and the full suite only when a shared package changed. This scales tests to the change; it does not relax the ship-quality bar (run it for real, screenshots, polish) when the work is a product build.
- Leave out generic advice ("write clean code") and anything a linter or CI already enforces.

## Before calling it done
1. Run it for real (simulator, device build, or browser) and screenshot it, icon included.
2. Critique the screenshots against the brief and the best-in-class examples, fix the weakest things, look again. At least one full polish pass.
3. Report with screenshots, what was polished, and what is still rough. Never call a rough first draft finished.

## The person's checkpoints
The agents build it, not the person. Ask for about five minutes of direction at two early checkpoints instead of a running critique: (1) pick from the three icon and visual directions before the build goes deep, and (2) judge screenshots of the first polished pass. Bring each checkpoint ready to choose; keep building between and after them without waiting.

## Delivery
For Apple builds, ship to an internal TestFlight group with automatic distribution that already includes the person, so new builds simply appear for them. Apple needs one first-time accept per app; after that, no invites.

## When briefing another agent or CLI
Put this bar in the brief (or confirm the agent's global instructions file already carries it: `~/.codex/AGENTS.md` for Codex, `~/.claude/CLAUDE.md` for Claude Code and Grok CLI). A one-line ask like "build a mahjong game" must go out with the bar attached, never bare.
