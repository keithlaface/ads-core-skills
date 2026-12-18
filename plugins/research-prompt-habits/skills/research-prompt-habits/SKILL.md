---
name: research-prompt-habits
description: >-
  Use this when writing a research brief or research ask for another bot or
  model, or when doing a deep research pass yourself.
---
# Research-prompt habits

Based on xAI's official multi-agent prompting guide (https://docs.x.ai/developers/model-capabilities/text/multi-agent).

The aim is a sharp, structured and sourced answer, not a broad overview.

## Template
```
Research <topic>. Cover exactly these dimensions: <A, B, C, D>.
Present findings as a comparison table with columns: <...>.
Cite <type of sources you trust, e.g. official docs, recent papers, industry reports, or the live system that holds the number>.
Context: <who this is for / what is being decided / constraints>.
```

## Habits
1. Name the exact dimensions to cover, not a broad topic alone.
2. Ask for structured output when it helps, such as a comparison table with named columns.
3. Name the types of sources you trust.
4. Give context: who it's for, what is being decided, and the constraints.
5. For a deep topic, start broad and narrow it with follow-up questions, rather than putting everything in one prompt.

## Limits
These habits do not replace live checking: facts in the answer still get checked against a live source before anyone relies on them, and the answer says plainly what couldn't be verified. Don't wait for a go on reversible research work.
