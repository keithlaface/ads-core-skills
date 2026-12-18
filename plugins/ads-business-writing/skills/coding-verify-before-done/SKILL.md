---
name: coding-verify-before-done
description: >-
  Use this when a bot or coding agent makes a nontrivial feature, bugfix, UI,
  CLI or service change: prove the change works by running it, not by assuming.
---
# Coding: verify before done

**Goal:** every nontrivial change ships with proof that it works, gathered by driving the real thing.

## When
- A nontrivial feature, bugfix, or UI, CLI or service change is being made.
- The repo has no scripted way to launch, drive and prove its behavior yet, or its list of features may be out of date.

## Steps
1. **Before coding,** write down what "done" means for this change in terms a user would see, and which existing features it could affect.
2. **If the repo has no scripted verification,** create one: a short `verify-<app>` note or script in the repo that says how to launch the app, how to drive each main feature, and what evidence to capture (screenshots, output, logs). Run it once on the unchanged app to prove it works.
3. **Build the smallest change that meets the bar.** Remove before you add; don't widen the scope.
4. **After the change, drive the affected features for real** (browser, simulator, device build, CLI or API call), capture the evidence, and clean up any test data.
5. **If the feature list looks stale,** update it and re-run before claiming done.
6. **Report once:** what changed, what you ran, what it showed (with the evidence path or link), the time you checked, and anything still blocked and who can unblock it.

## Don't
- Skip proof because a command or CI job said "ok."
- Treat a passing build as a passing feature.
- Call a rough first draft finished.
