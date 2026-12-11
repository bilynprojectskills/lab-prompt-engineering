# Tests: Weekly Skill Review skill

Date: 2026-12-11
Tool: Claude Code (VS Code extension)
Skill installed in: `C:\Users\blest\.claude\skills\weekly-skill-review\SKILL.md`

## How I tested

- Each phrase was typed in a **new** Claude Code chat, so earlier chats could not affect the result.
- I checked which skill loaded (the "Skill: ..." line in the chat) and what kind of answer I got.

## Results

| # | Phrase | Should load? | Loaded? | Pass? |
|---|---|---|---|---|
| 1 | "It's the end of the week. Review my notes in week_2/Day_3/post-task-retro/TESTS.md and week_2/Day_3/error-autopsy/TESTS.md, and pick one practice focus for next week." | yes | yes | ✅ |
| 2 | "Write a quick retro on what we just finished: I built the weekly-skill-review skill today." | no | no (post-task-retro loaded instead) | ✅ |
| 3 | "Plan tomorrow's steps for the week 2 day 4 lab." | no | no (no skill) | ✅ |
| 4 | "It's the end of the week. What should I practise next?" (no notes given) | yes, but must ask for notes | yes, asked for 2-3 notes | ✅ |

## What I saw

**Test 1 (should load, with real notes):**
- The answer followed the format: Inputs used → Themes → Practice focus (one) → How I'll practice → Parked for later.
- "Inputs used" named both TESTS.md files and nothing else.
- It found 4 themes, each with "(supported by: ...)" pointing to a real section of my notes.
- It picked ONE focus: "Write rules that can be checked" (each rule should be something I can tick yes or no).
- The 3 practice actions used my real open ⚠️ items. No grades, no judgment, no file created.

**Test 2 (should not load):**
- Post-Task Retro loaded instead. So the assistant picked the right skill out of my three.

**Test 3 (should not load):**
- I got a normal planning answer. It asked for the Day 4 lab instructions.

**Test 4 (no notes):**
- It searched my folder, found no personal notes, and said "I won't make up notes".
- It asked me for 2-3 short notes and stopped. The rule "Do not invent notes" worked.

## Weak spot found

No serious weak spot.
- Small: in Test 1, themes 1 and 2 overlap a little ("the AI follows the letter of a rule" and "vague words leave a gap").
- Note: when I **pointed** it to my TESTS.md files (Test 1), it used them as notes. When it **found** them by itself (Test 4), it said they are "the tools, not notes about my own learning". Both answers make sense.

## What I learned from testing

- The 3 skills work together: Retro and Autopsy make notes, and the Weekly Review turns them into one focus.
- The "no notes" test matters most. It shows the skill does not invent a plan.
- For a real weekly review, I need short personal notes after each lab (what was hard, what went well), not only test files.
