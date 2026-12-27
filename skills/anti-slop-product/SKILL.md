---
name: anti-slop-product
description: Rules that keep AI-built software from reading as AI slop, across interface, behaviour, copy, code and security. Use when building or redesigning an app, website, dashboard, landing page, tool or game, when writing a sizeable piece of code, and when reviewing something that "looks AI-generated", "generic", "vibe-coded" or "like a template".
---

# Anti-slop product rules

Slop starts where nobody made a decision. A purple gradient is a problem when nobody chose it, and a fine choice when somebody did. Code is slop when it looks finished, nobody checked it, and the next person pays for that.

So the question for every default is: **who chose this, and why?** If there is no answer, choose.

## Which way to use this

- **Building:** settle "Before you start" first, follow the rules as you work, then go through "Before you say done".
- **Redesigning:** keep a runnable copy of the old version before the first edit. Afterwards go through the same screens and tasks in both and list what got worse, not only what got better. Fix those losses or name them.
- **Reviewing:** look at the running product as well as the source. Report each finding with its location, the rule it breaks and the fix, worst first. Separate what you saw from what you infer. If the work is already deliberate, say so and stop.

What the user asks for outranks every rule here. A dark theme or a monospace font they requested is a decision, not slop. An existing design system outranks this list too.

## Before you start

1. **Name the subject.** Who opens this, what for, and what objects, words and materials belong to that world? Take the look from the answer.
2. **Swap test.** Put another product's name on the design. If it still fits, the design belongs to nobody. Fix that before writing code.
3. **Do not repeat your last project.** Models change their designs far less than people do when the subject changes. If you can see earlier work, avoid reusing its palette, typeface and layout.
4. **Do not escape one template into the next.** The second generation of defaults: cream background with terracotta and a serif; near-black with one bright accent; tiny uppercase monospace labels; one headline word in italics or colour; 01/02/03 markers on things that are not a sequence.

## Interface

5. **Show the product itself.** A real screen, real data, the real object. Abstract icons do not stand in for it.
6. **No grids of identical cards** made of an icon, a heading and two lines. If items differ in importance, let them look different. When you remove a frame, keep whatever told people the item can be pressed.
7. **Choose the typeface.** Inter, Geist, Roboto, Space Grotesk and the system font are fine when you can say why. Check that the font covers every language the product ships in.
8. **No pill badge above the main heading** unless it carries actual news.
9. **Restyle stock components.** Untouched shadcn/Tailwind, Material or Bootstrap defaults are recognised at once.
10. **Radius, shadow and spacing carry meaning.** Not one radius on everything. Related things sit close, unrelated things sit apart.
11. **Open with the question the person came to answer.** A row of four stat tiles is not the default answer. Never show the same figure twice on one screen.
12. **Give each colour a job:** action, danger, selected. No coloured card edges, glows or gradient text without a reason.
13. **Motion answers an action.** No fade-in on every block as the page scrolls.
14. **Emoji are not icons,** and they do not belong in messages like "🎉 Added!".

## Behaviour

15. **Every control works or is absent, and looks like a control.** No dead links, no "coming soon" sections nobody asked for. Options that look like plain text until the pointer is over them fail on a phone, where there is no hover.
16. **If you described it, it exists.** Compare your own summary with the result, item by item, before handing over.
17. **Build every state:** empty, loading, error, very long text, zero, a thousand rows, offline.
18. **Numbers agree.** Totals match their rows and counters match their lists, in sample data as well.
19. **Finish the handling:** keyboard use, visible focus, undo, input that survives a mistake. This is where it shows that somebody used the product.

## Copy

20. **Invent nothing.** No testimonials, customers, "47% faster", awards or addresses. If the data does not exist, the section does not exist. Label sample data as sample data.
21. **Be specific:** price, limits, timing, what the product does not do. "Everything you need to…" fits anyone.
22. **Errors say what happened and what to do next.** "Something went wrong" does neither.

## Code

23. **Comments say why, not what.** Delete `// Get file icon` above `getFileIcon`. Keep constraints, reasons and workarounds.
24. **Search the project before writing a helper.** One rule lives in one place.
25. **Write the simplest thing that solves the task.** No classes, options or layers for a single caller or an imagined future.
26. **Do not swallow errors.** An empty `catch` is allowed only where the loss does not matter, with a comment saying why. Never turn a failure into an empty string or a zero.
27. **Do not guard against the impossible.** Validate at the edges: user input, files, network.
28. **Fix the cause, not the place where it surfaced.** Never use `setTimeout` as a plaster, `any` to silence the compiler, deletion of the method in the way, or a test edited to match wrong output.
29. **Clean up:** unused files, unused dependencies, scaffolding, `console.log`, the template's README.
30. **Keep it readable.** One idea per line, lines up to about 120 characters, words for names. Code compressed until nobody can review it is slop too.
31. **Change what the task needs and nothing else.** If a change cannot be explained in two sentences, split it.

## Security

32. **No keys or passwords in code that reaches the browser.** A password compared in the browser protects nothing.
33. **The server checks permissions on every request.** Data is closed by default.

## Before you say done

34. **Run it and walk the whole user path,** including a page reload. "Should work" does not count.
35. **A test must fail on the broken code.** If it passes before the fix, it checks nothing. The number of checks proves little: break the important behaviour on purpose, in a copy, and see whether anything fails. Include what the user sees, such as a serious warning shown as a mild one.
36. **Shrink a screenshot to 25%.** If the silhouette could be any other site, return to rule 1.
37. **Say what is unfinished and what you did not check.**
38. **Write down the reasons.** Record decisions and rejected options where the project keeps them, so the next person can tell intent from accident.

## Do not over-correct

These get blamed for the "AI look" but did not separate AI-built sites from professional ones in the comparison behind this skill: a purple accent, a centred heading, glass blur, coloured glow, words like "seamless" and "unlock". Removing them alone changes little. The stronger signs were a missing product, stock components and typefaces, repeated icon cards and invented people.

Removing decoration can remove meaning. Before deleting a border, colour or icon, ask what it told the user, and keep that message in another form.

Familiar layouts help people find their way. Keep the structure they expect, and put the character where the product is.

Read [references/evidence.md](references/evidence.md) when someone asks where a rule comes from or disputes it. It is not needed for ordinary work.
