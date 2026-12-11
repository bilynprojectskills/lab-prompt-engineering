---
name: post-task-retro
description: Writes a short learning note after a task is finished. Use it when the user finished a lab, a debug session, a research or a piece of code and wants to capture what they learned. Trigger words - retro, retrospective, wrap-up, debrief, lessons learned, what did I learn, after finishing.
---

## When to use
- The user says the task is done, submitted or finished and wants to keep a learning note.
- The user asks for a retro, debrief, wrap-up or "what did I learn?".
- The user finished a lab, a debug session or a research and wants a short close-out.

## When not to use
- The work is still going on (the user wants more code or a fix).
- The user has an open error to fix (use Error Autopsy instead).
- The user wants a review of the whole week (use Weekly Skill Review instead).

## Steps
1. Check the task is really finished. If not, ask: "Do you want a mid-point note, or finish first?"
2. Say what was finished (the file, the result or the decision).
3. Say how it was checked (a test, a command, a screenshot, the lab requirements).
4. Pick one thing that worked and one risk or mistake. Turn them into ONE rule for next time, in one sentence.
5. Keep it short. For a small task, write one line per section.

## Output format
Unless the user asks for another shape, answer like this:

```markdown
## Outcome
- What I finished:
- How I verified it:

## What I Learned
- Worked:
- Risk or mistake:
- Reusable rule:
```

## Rules
- Do not rewrite the whole session, keep only what matters.
- Do not invent lessons that were not in the work.
- Do not create files unless the user asks. The retro is for the user's own notes.
- Stay focused on learning. This is not a status report for a manager.
