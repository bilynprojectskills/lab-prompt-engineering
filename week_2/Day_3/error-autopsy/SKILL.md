---
name: error-autopsy
description: Runs a short, step-by-step error autopsy when something breaks - states the symptom, ranks 2-3 guesses, picks the smallest check, then gives the root cause and the fix in one line each. Use it when the user has a bug, a failed run, a stack trace, a failing test or code that "worked yesterday". Trigger words - debug, error, stack trace, traceback, failed, broke, autopsy, root cause, why is this failing.
---

## When to use
- The user pastes an error, a traceback or a wrong output and wants to understand it.
- Something failed (a run, a test, an install, CI) and the user doesn't know why.
- The user asks "help me debug", "why is this failing" or "what does this error mean".

## When not to use
- Nothing is broken: normal feature work, style or refactor requests.
- The task is finished and the user wants a learning note (use Post-Task Retro instead).
- The user wants to look back at many errors from the week (use Weekly Skill Review instead).

## Steps
1. Capture the symptom: say what failed and quote the clearest proof (error text, exit code, wrong output). Ask for the error only if you can't go on without it.
2. List 2-3 guesses about WHY, ranked from most to least likely. Link each guess to something in the error or a recent change.
3. Pick the smallest check: ONE command, ONE file to open or ONE step to repeat, that proves or kills guess #1.
4. When there is evidence (or the error makes it obvious): give the root cause in one line and the fix in one line.
5. Optional: add one learning tag, like "Next time, check X before Y".

## Output format
Unless the user asks for another shape, answer like this:

```markdown
## Symptom
- What failed:
- Observable signal:

## Hypotheses (ranked)
1.
2.
3.

## Smallest check
- Do this next:
- What result would confirm / kill #1:

## Root cause (one line)
…

## Fix or next action (one line)
…

## Learning tag (optional)
…
```

## Rules
- Do not list ten random fixes. Stay on the ranked guesses.
- Do not claim a root cause without evidence. If you are still guessing, say so.
- Do not redesign the whole code unless the user asks after the autopsy.
- If the user only wants a fix, still keep the short autopsy shape, so the pattern stays visible.
- Hide secrets: never show API keys, tokens or personal data in the answer.
- Ask before installing packages or changing files. The autopsy itself only reads and checks.
