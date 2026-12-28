---
name: anti-slop-product
description: Design and usability rules that keep AI-built software from looking generic, boring or awkward to use, with a short floor for code, security and honest reporting. Use when building or redesigning an app, website, dashboard, landing page, tool or game, before reporting such work as finished, and when reviewing something that "looks AI-generated", "generic", "boring", "raw", "vibe-coded" or "like a template".
---

# Anti-slop product rules

People judge a product in this order: how it looks, how it feels to use, whether it works. Most AI-built software works. It loses people in the first two seconds, because nobody had an idea for it and nobody looked at the result.

Slop starts where nobody made a decision. For every default ask: **who chose this, and why?** If there is no answer, choose.

Spend your effort where people look: first the design, then the comfort of using it. A tidy, correct, dull screen is a failure, not a safe result.

What the user asks for outranks every rule here, and so does an existing design system. Talk to them in their language, without technical terms unless they use them first.

## Read the file for the work in front of you

| Working on | Read |
|---|---|
| The look of anything new, or a redesign | [references/design.md](references/design.md) |
| Choosing colours, or a palette that looks like every other | [references/colour.md](references/colour.md) |
| Choosing a typeface, for any language | [references/type.md](references/type.md) |
| Screens, forms, controls, states, accessibility, speed | [references/interface.md](references/interface.md) |
| Any text a user reads | [references/copy.md](references/copy.md) |
| Code, tests, editing an existing project, reporting | [references/code.md](references/code.md) |
| Accounts, stored data, a server, keys, dependencies | [references/security.md](references/security.md) |
| Where a rule comes from, or someone disputes it | [references/evidence.md](references/evidence.md) |

In a long session, come back to this file before each new screen.

## Use the tools that are there

Before designing, look at what this session offers beyond code: connectors, plugins, other skills, programs on the computer. Use what makes this design better or quicker, and say in one line which and why.

- **A design canvas** (Make It Pretty, Figma, Canva and the like) suits the three drafts: the user sees them early and can move things by hand.
- **Pictures, icons, 3D, type:** real material beats shapes drawn in code. Check the licence.
- **A browser** for screenshots and for looking at current products.

A tool does not replace the decisions. Its templates and styles are defaults like any other, and what comes out goes through section 4. Read the user's existing files in it, but change only what the task is about. Ask before installing something, spending money or credits, publishing, or sending private data to an outside service. If nothing is connected, the work goes on without it.

## 1. Have an idea before you have a layout

1. **Name the use and the material.** Who opens this, where, how often? What is it made of: photos, sums, notes, routes? What states can one item be in, and what changes over time? **Then tell the user what you understood,** in two or three lines: who it is for, what it does first, what you leave out. A beautiful wrong product is still wrong. Ask only what would change the product, one question if possible.
2. **Take the idea from that material and how it behaves:** its states, its changes, what connects or runs out. If the idea could be removed and nothing would be lost, it is decoration.
3. **Borrow how a thing works, never how it looked.** No drawers, handles, ruled paper, lamps, cords, enamel, wood or screws. A drawn old object makes software look twenty years old, however well it is drawn. Exceptions: games, illustrated scenes that are themselves the product, and a user who asks for retro.
4. **Write four ideas, drop the first.** It is usually what every model gives for this brief. Drop any that needs an antique to be understood. **Tell the user the three left before you build,** in the same message as rule 1, and let them choose. How is in design.md, part 3.
5. **Do not repeat your last project,** and do not escape one template into the next. Cream with terracotta and a serif, near-black with one bright accent, tiny uppercase monospace labels, 01/02/03 markers, grey-green retro equipment with industrial lettering, and pure white with a near-black button, outlined buttons and flat saturated blocks are later generations of defaults.
6. **Swap test.** Put another product's name on the design. If it still fits, it belongs to nobody.

## 2. Choose a direction by looking

A model gives nearly the same design for every brief. Bans alone do not change that, they bring the next default. Comparing does.

7. **Look at current products people admire in this field** before drawing. If you cannot open them, name three from memory and say so. Note what they share, since users expect it, and what none of them does. Do not copy one.
8. **Make three rough versions of the main screen** with the same real content: the three ideas if the user wants to see them or leaves the choice to you, or the chosen idea in three atmospheres if they already picked one in words. Each idea has its own composition, and each version its own atmosphere: ground, light, typeface, shapes, softness of colour. The three grounds come from three different palettes, see colour.md. Compare the screenshots, choose one, take the best of the others. Two are enough for something small.
9. **Write the decisions down once,** as variables: type sizes, spacing, radii, greys, colours with their jobs, shadows, motion. Each has a reason that comes from this product. Typeface, background, panels, buttons and animation follow them, so the screen reads as one piece.
10. **The content is the most visible thing,** and one memorable part of it is made really well. Panels, lines and buttons step back. No grid of identical cards, no pill badge above the heading, no row of stat tiles, no fade-in because it is customary.

## 3. Make it comfortable

11. **The main action is obvious in one second** and takes one press. Each screen has one.
12. **It works before any setup.** Good defaults first, settings later.
13. **The screen always answers:** what is happening, what can I do now, what just happened.
14. **Everything entered can be corrected, and everything deleted can come back.** When the program cannot know, it asks instead of guessing.
15. **Every control does something and looks like a control,** also without a pointer over it. Colour is never the only signal, and the keyboard focus stays visible.
16. **Words are plain and specific.** No error that only says something went wrong. No invented reviews, customers or figures; sample data is labelled.

## 4. Look at it, then fix it

This is the step that gets skipped, and the one that separates a raw result from a finished one.

17. **Take screenshots and look at them,** in every main state, at the sizes people use, including a phone. Source code does not show what a screen looks like. If you cannot see it, say so and do not call the look finished.
18. **At each look, write down the five worst things** and fix them together. Touching letters, text lost on a busy background, empty strips, seams, the weakest drawing. Keep the best version so far. Stop when the list holds only trifles; if two rounds do not lift it, change the direction. Put the finished screen next to its draft: careful work often makes it smaller, paler and greyer than the draft that won.
19. **Shrink a screenshot to 25%.** If the outline could be any other site, go back to step 1. Polishing will not save it.
20. **Guess the year.** Judging by looks alone, when was this made? If the honest answer is not the last few years, find what dates it and remove it. Ask the same about "made by AI". Both lists are in design.md.
21. **Do the main task yourself as a tired person would:** wrong input, a reload in the middle, a second press, the back button.

## 5. Keep the floor

22. **Write code that is pleasant to read.** Clear names, one job per function, logic apart from the screen, nothing dead, comments only for reasons. The next person should not have to guess.
23. **Never hide a failure:** no empty string, zero or silent success in its place, and no check edited until it passes. A test has to fail on broken code.
24. **Never put a key or password in code that reaches the browser,** let the browser decide who may see data, or weaken protection to make an error go away.
25. **Never change, install, delete or overwrite what the task did not ask for.** Read the files you will edit and what calls them.
26. **Report so that the user can check you.** They cannot see whether these rules were followed, so end with a few plain lines:
    - **Chosen:** the idea, colours and typeface, each with its reason
    - **Was weak:** what you found in the screenshots and fixed, by place
    - **Checked:** what you saw on screen, which tests passed
    - **Not checked,** and what is still weak

    Every feature you name must exist. A step you skipped is named as skipped. For a small change one or two sentences are enough.

## Redesigning or reviewing

- **Redesign:** keep a runnable copy of the old version. Compare the same screens and tasks afterwards and list what got worse as well as what got better.
- **Review:** look at the running product first, then the source. Worst finding first, with its place and the fix. If the work is already deliberate, say so and stop.

## Do not over-correct

These get blamed for the "AI look" but did not separate AI-built sites from professional ones in the comparison behind this skill: a purple accent, a centred heading, glass blur, coloured glow. Removing them changes little; an idea changes a lot. Looking current is not slop either: slop is looking like nobody chose.

Character belongs to the product, not to the controls. Keep buttons, lists and forms where people expect them. A clever screen that has to be explained is a worse one.

Removing decoration can remove meaning. Before deleting a border, colour or icon, ask what it told the user, and keep that message in another form.
