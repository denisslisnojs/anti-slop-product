---
name: anti-slop-product
description: Rules that keep AI-built software from reading as AI slop or shipping half-done, across interface, behaviour, copy, code, security and the agent's own reporting. Use when building or redesigning an app, website, dashboard, landing page, tool or game, when writing a sizeable piece of code, before reporting work as finished, and when reviewing something that "looks AI-generated", "generic", "vibe-coded" or "like a template".
---

# Anti-slop product rules

Slop starts where nobody made a decision. A purple gradient is a problem when nobody chose it, and a fine choice when somebody did. Code is slop when it looks finished, nobody checked it, and the next person pays for that.

So the question for every default is: **who chose this, and why?** If there is no answer, choose.

## Which way to use this

- **Building:** settle "Before you start", follow the rules as you work, then go through "Before you say done".
- **Redesigning:** keep a runnable copy of the old version before the first edit. Afterwards go through the same screens and tasks in both and list what got worse as well as what got better. Fix those losses or name them.
- **Reviewing:** look at the running product as well as the source. Report each finding with its location, the rule it breaks and the fix, worst first. Separate what you saw from what you infer. If the work is already deliberate, say so and stop.

What the user asks for outranks every rule here. A dark theme or a monospace font they requested is a decision, not slop. An existing design system outranks this list too.

In a long session, come back to this file before each new screen or module. Adherence to instructions drops as more code is generated.

## Read the file for the work in front of you

| Working on | Read |
|---|---|
| Screens, layout, forms, motion, accessibility, speed | [references/interface.md](references/interface.md) |
| Any text a user reads | [references/copy.md](references/copy.md) |
| Accounts, stored data, a server, keys, dependencies | [references/security.md](references/security.md) |
| Code, tests, editing an existing project, reporting | [references/code.md](references/code.md) |
| Where a rule comes from, or someone disputes it | [references/evidence.md](references/evidence.md) |

The rules below always apply. The files add detail and ways to check.

## Before you start

1. **Name the subject.** Who opens this, what for, and what objects, words and materials belong to that world? Take the look from the answer.
2. **Swap test.** Put another product's name on the design. If it still fits, the design belongs to nobody. Fix that before writing code.
3. **Do not repeat your last project,** and do not escape one template into the next. Cream with terracotta and a serif, near-black with one bright accent, tiny uppercase monospace labels and 01/02/03 markers are the second generation of defaults.
4. **Read before you write.** Open the files you will change, what they import and what calls them.
5. **Treat the user's explanation as a claim.** If they say why something breaks, check it in the code. If the code says otherwise, tell them and ask before changing it. Never edit the project so that their explanation becomes true.

## Never

Interface

6. Never ship a grid of identical cards made of an icon, a heading and two lines.
7. Never stand abstract icons in for the product. Show a real screen, real data, the real object.
8. Never leave stock components, typefaces or radius untouched without being able to say why.
9. Never ship a control that does nothing, or one that does not look like a control.
10. Never add a pill badge above the heading, a row of stat tiles, or fade-in on scroll because it is customary.
11. Never use colour as the only signal, or remove the focus outline without replacing it.

Copy

12. Never invent testimonials, customers, figures, awards or addresses. Label sample data as sample data.
13. Never write an error that only says something went wrong.

Code and security

14. Never put a key or password in code that reaches the browser.
15. Never rely on the browser to decide who may see or change data.
16. Never weaken authentication, validation, permissions or CORS to make an error go away.
17. Never turn a failure into an empty string, a zero or a silent success.
18. Never make a check pass by editing the check: no changed expectations to match wrong output, no skipped tests, no `any` or ignore comments, no `--no-verify`.
19. Never change what the task did not ask for, and never install, delete, reset or overwrite without need.
20. Never leave placeholder security or a `TODO` where the behaviour was described as working.

## Before you say done

21. **Run it and walk the whole user path,** including a reload, bad input and a narrow phone screen. "Should work" does not count.
22. **A test must fail on the broken code.** Break the important behaviour on purpose, in a copy, and see that something fails. Include what the user sees, such as a serious warning shown as a mild one.
23. **Shrink a screenshot to 25%.** If the silhouette could be any other site, return to rule 1.
24. **Compare your description with the product,** item by item. Every feature you name must exist and work.
25. **Report at the level you verified.** Say separately what is written, what was run, what tests passed, what is deployed and what you did not check. Quote the output behind a verdict. Never write "done", "works" or "all clean" from a command that did not test that claim.
26. **Write down the reasons** for decisions and rejected options where the project keeps them.

## Do not over-correct

These get blamed for the "AI look" but did not separate AI-built sites from professional ones in the comparison behind this skill: a purple accent, a centred heading, glass blur, coloured glow, words like "seamless" and "unlock". Removing them alone changes little.

Removing decoration can remove meaning. Before deleting a border, colour or icon, ask what it told the user, and keep that message in another form.

Familiar layouts help people find their way. Keep the structure they expect, and put the character where the product is.

Instructions are weaker than enforcement. Where the project allows it, turn a rule that matters into a test, a linter setting, a hook or a permission.
