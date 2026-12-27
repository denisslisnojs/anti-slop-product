---
name: anti-slop-product
description: Design and usability rules that keep AI-built software from looking generic, boring or awkward to use, with a short floor for code, security and honest reporting. Use when building or redesigning an app, website, dashboard, landing page, tool or game, before reporting such work as finished, and when reviewing something that "looks AI-generated", "generic", "boring", "raw", "vibe-coded" or "like a template".
---

# Anti-slop product rules

People judge a product in this order: how it looks, how it feels to use, whether it works. Most AI-built software works. It loses people in the first two seconds, because nobody had an idea for it and nobody looked at the result.

Slop starts where nobody made a decision. For every default ask: **who chose this, and why?** If there is no answer, choose.

Spend your effort where people look: first the design, then the comfort of using it. A tidy, correct, dull screen is a failure, not a safe result.

What the user asks for outranks every rule here, and so does an existing design system.

## Read the file for the work in front of you

| Working on | Read |
|---|---|
| The look of anything new, or a redesign | [references/design.md](references/design.md) |
| Screens, forms, controls, states, accessibility, speed | [references/interface.md](references/interface.md) |
| Any text a user reads | [references/copy.md](references/copy.md) |
| Code, tests, editing an existing project, reporting | [references/code.md](references/code.md) |
| Accounts, stored data, a server, keys, dependencies | [references/security.md](references/security.md) |
| Where a rule comes from, or someone disputes it | [references/evidence.md](references/evidence.md) |

In a long session, come back to this file before each new screen.

## 1. Have an idea before you have a layout

1. **Name the subject's world.** Who opens this, where, in what mood? List the objects, places, sounds, documents and words of that world.
2. **Find an object that already does the job.** The best idea explains the function: a train ride already has a departure, a time on the way and a stop, so it can be a focus timer. If the picture could be removed and nothing would be lost, it is decoration. Look further.
3. **Write three ideas from different worlds, drop the first.** The first one is usually what every model gives for this brief. Choose the one a person would describe to a friend in a sentence.
4. **Swap test.** Put another product's name on the design. If it still fits, it belongs to nobody.
5. **Do not repeat your last project,** and do not escape one template into the next. Cream with terracotta and a serif, near-black with one bright accent, tiny uppercase monospace labels and 01/02/03 markers are the second generation of defaults.

## 2. Give it one thing worth looking at

6. **One memorable thing, made properly.** Put most of the drawing effort there and keep everything around it quiet. Many small effects add up to nothing.
7. **Show the thing itself:** a real screen, real data, the real object. No abstract icons in its place, no grid of identical cards with an icon, a heading and two lines.
8. **Let the picture carry information.** Time, amount, progress or state should be readable from it.
9. **Every colour, typeface, radius and movement has a reason.** No untouched stock components, no pill badge above the heading, no row of stat tiles, no fade-in on scroll because it is customary.

## 3. Make it comfortable

10. **The main action is obvious in one second** and takes one press. Each screen has one.
11. **It works before any setup.** Good defaults first, settings later.
12. **The screen always answers:** what is happening, what can I do now, what just happened.
13. **Everything entered can be corrected, and everything deleted can come back.** When the program cannot know, it asks instead of guessing.
14. **Every control does something and looks like a control,** also without a pointer over it. Colour is never the only signal, and the keyboard focus stays visible.
15. **Words are plain and specific.** No error that only says something went wrong. No invented reviews, customers or figures; sample data is labelled.

## 4. Look at it, then fix it

This is the step that gets skipped, and the one that separates a raw result from a finished one.

16. **Take screenshots and look at them,** in every main state, at the sizes people use, including a phone. Source code does not show what a screen looks like. If you cannot see it, say so and do not call the look finished.
17. **At each look, write down the five worst things** and fix them together. Touching letters, text lost on a busy background, empty strips, seams, the weakest drawing. Repeat until the list holds only trifles; two or three rounds are normal.
18. **Shrink a screenshot to 25%.** If the outline could be any other site, go back to step 1. Polishing will not save it.
19. **Do the main task yourself as a tired person would:** wrong input, a reload in the middle, a second press, the back button.

## 5. Keep the floor

20. **Write code that is pleasant to read.** Clear names, one job per function, logic apart from the screen, nothing dead, comments only for reasons. The next person should not have to guess.
21. **Never hide a failure:** no empty string, zero or silent success in its place, and no check edited until it passes. A test has to fail on broken code.
22. **Never put a key or password in code that reaches the browser,** let the browser decide who may see data, or weaken protection to make an error go away.
23. **Never change, install, delete or overwrite what the task did not ask for.** Read the files you will edit and what calls them.
24. **Report what you verified.** Say apart what is built, what you saw on screen, what tests passed and what nobody checked. Every feature you name must exist.

## Redesigning or reviewing

- **Redesign:** keep a runnable copy of the old version. Compare the same screens and tasks afterwards and list what got worse as well as what got better.
- **Review:** look at the running product first, then the source. Worst finding first, with its place and the fix. If the work is already deliberate, say so and stop.

## Do not over-correct

These get blamed for the "AI look" but did not separate AI-built sites from professional ones in the comparison behind this skill: a purple accent, a centred heading, glass blur, coloured glow. Removing them changes little; an idea changes a lot.

Character belongs to the product, not to the controls. Keep buttons, lists and forms where people expect them. A clever screen that has to be explained is a worse one.

Removing decoration can remove meaning. Before deleting a border, colour or icon, ask what it told the user, and keep that message in another form.
