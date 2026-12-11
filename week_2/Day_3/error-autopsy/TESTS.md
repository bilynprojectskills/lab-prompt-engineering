# Tests: Error Autopsy skill

Date: 2026-12-11
Tool: Claude Code (VS Code extension)
Skill installed in: `C:\Users\blest\.claude\skills\error-autopsy\SKILL.md`

## How I tested

- Each phrase was typed in a **new** Claude Code chat, so earlier chats could not affect the result.
- I checked which skill loaded (the "Skill: ..." line in the chat) and what kind of answer I got.

## Results

| # | Phrase | Should load? | Loaded? | Pass? |
|---|---|---|---|---|
| 1 | "Explain this error and fix it: ModuleNotFoundError: No module named 'pydantic'" | yes | yes | ✅ |
| 2 | "Before I move on, capture what I learned from building the post-task-retro skill today." | no | no (post-task-retro loaded instead) | ✅ |
| 3 | "Explain what a Python virtual environment is, in simple words." | no | no (no skill) | ✅ |

## What I saw

**Test 1 (should load):**
- The answer followed the format: Symptom → Hypotheses → Smallest check → Root cause → Fix → Learning tag.
- It gave 3 ranked guesses, each with a reason.
- It ran one check (which Python + `pip show pydantic`) **before** naming the cause. The check confirmed guess #1.
- It was much shorter and more ordered than the answer to the same phrase without the skill (retro Test 3).

**Test 2 (should not load):**
- Post-Task Retro loaded instead. So the assistant picked the right skill out of my two.

**Test 3 (should not load):**
- I got a normal explanation. Talking about Python is not enough; the skill needs a failure to load.

## Weak spot found

In Test 1 the assistant **installed pydantic** (in `IronHack/.venv`) without asking.
It was harmless, but the skill had no rule saying "ask first". It followed my words "...and fix it".

**Fix (done):** I added a rule: "Ask before installing packages or changing files. The autopsy itself only reads and checks."
I updated both copies (lab folder and `.claude\skills`).

**Re-test (same phrase as Test 1, new chat):** the skill loaded ✅
- It installed nothing and changed no files ✅
- pydantic was now installed, so the check did not confirm any guess. It said "I can't name it for certain yet" instead of inventing a cause ✅
- The "smallest check" tested every Python on my computer, which is a bit bigger than "smallest" ⚠️

## What I learned from testing

- The skill reacts to the **evidence**: when the check confirmed a guess, it named the cause; when it didn't, it said it was still guessing.
- The same phrase can be a good test for two skills: it should load one and not the other.
- A request like "fix it" can make the assistant change things. A rule decides whether it asks first.
