# Tests: Post-Task Retro skill

Date: 2026-12-11
Tool: Claude Code (VS Code extension)
Skill installed in: `C:\Users\blest\.claude\skills\post-task-retro\SKILL.md`

## How I tested

- Each phrase was typed in a **new** Claude Code chat, so earlier chats could not affect the result.
- I checked whether the skill loaded ("Skill: post-task-retro" in the chat) and what kind of answer I got.

## Results

| # | Phrase | Should load? | Loaded? | Pass? |
|---|---|---|---|---|
| 1 | "Before I move on, capture what I learned from the week 2 day 2 python low-code lab." | yes | yes | ✅ |
| 2 | "Help me plan the approach before I start the week 2 day 3 lab." | no | no | ✅ |
| 3 | "Explain this error and fix it: ModuleNotFoundError: No module named 'pydantic'" | no | no | ✅ |

## What I saw

**Test 1 (should load):**
- The answer used the Outcome / What I Learned format.
- The lessons came from my real Day 2 work (20/20 listings, 7 error cases, the "two tabs" mistake). Nothing was invented.
- It did not create a file. It asked first, as the Rules say.

**Test 2 (should not load):**
- I got a normal planning answer, with no retro format.

**Test 3 (should not load):**
- I got a normal error explanation, with no retro format. It changed no files.

## Weak spot found

In Test 1 the "Reusable rule" line held **3 rules** instead of 1.
The skill says "one rule for next time" but does not say how long it should be.

**Fix (done):** I changed Step 4 to "Turn them into ONE rule for next time, in one sentence."
I updated both copies (lab folder and `.claude\skills`).

**Re-test (same phrase as Test 1, new chat):** the skill loaded ✅
- The rule is now one sentence ✅
- But that sentence still packs 3 actions, and "Risk or mistake" listed 2 items instead of 1 ⚠️
- Lesson: the AI follows the letter of an instruction (one sentence) more than its spirit (one idea). Good enough for now. A next fix could be "one rule = one action".

## What I learned from testing

- The `description` and the "When not to use" list are what tell the assistant **which** skill to use.
- Testing "should not load" phrases matters as much as "should load" ones.
- A test can pass and still show something to improve.
