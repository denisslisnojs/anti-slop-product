# Evidence

## Contents

Comparisons 1 and 2, first use, limits, studies, practitioners, disagreements.

Collected on 27 and 28 December 2026. Two small comparisons made for this skill, plus published studies and practitioners' write-ups. Read the limits before quoting any number.

## Comparison 1: interfaces

22 sites and apps built with Lovable or Base44, against 22 products from established teams (YNAB, Basecamp, Linear, Stripe, Things, Plausible, Wise and others). One script read computed styles from every page at 1440×900.

| Sign | AI-built | Established teams |
|---|---|---|
| shadcn colour variables present | 22 of 22 | 1 of 22 |
| Common free or system typeface in the main heading | 19 of 22 | 7 of 22 |
| No large image or product screen on the page | 15 of 22 | 1 of 22 |
| Grid of identical icon cards | 12 of 22 | 3 of 22 |
| Pill badge above the main heading | 6 of 22 | 1 of 22 |
| Gradient text | 7 of 22 | 2 of 22 |
| **Did not separate the groups** | | |
| Purple accent | 3 of 22 | 7 of 22 |
| Centred main heading | 8 of 22 | 13 of 22 |
| Glass blur | 12 of 22 | 12 of 22 |
| Coloured glow | 5 of 22 | 6 of 22 |
| "Seamless", "unlock", "effortless" and similar words | 4 of 15 | 10 of 22 |

Two unrelated AI-built products carried testimonials from the same three people: Sarah Chen, Marcus Rivera and Aisha Patel. A third, a time tracker, showed praise for construction project management.

## Comparison 2: code

Ten public projects generated with Lovable, against eight written by people, mostly before AI coding assistants were common (Excalidraw 0.10, Focalboard 0.6, Jira Clone and others). Bundled UI components were counted separately.

| Sign | AI-generated | Written by people |
|---|---|---|
| Comments that contain a reason ("because", "otherwise", "workaround") | 5 of 808 | 110 of 2,519 |
| Comments that restate the next lines, median | 29% | 11.5% |
| Emoji per 1,000 lines, median | 2.3 | 0.1 |
| Dependencies, median | 50 | 17.5 |
| Bundled UI components in use | 5 to 14 of about 49 | not applicable |
| README left from the template | 10 of 10 | not counted |
| **Did not confirm the common claim** | | |
| Errors swallowed or only logged | 18 of 70 | 60 of 139 |
| Repeated blocks, median | 0.65% | 1.05% |

## First use on a real project

One small web app was reworked with an earlier draft of these rules, and both versions were compared screen by screen. Colours, copy and code structure improved. Two problems led to changes in the rules:

- Frames were removed from a row of options to avoid identical boxes. The options then looked like plain text, with an underline only on hover. The "never" rules on controls and interface.md now cover this.
- The project had 4,107 passing checks. Four faults were put into copies of the code, and two went unnoticed, including serious warnings shown in the mild colour. The rule that a test must fail on broken code now covers this.

This is one project with no control version made without the rules, so it does not show that the rules caused the improvement.

## Limits

- Both samples are small and hand-picked. They show direction, not rates.
- Most of the AI-built sites come from individuals and the others from funded companies. Part of the gap is budget and time.
- Established teams use AI too, so the groups are not pure.
- Several AI-built sites open straight into the app, where large images are less expected.
- All AI-generated samples come from two builders. Other tools may leave other marks.
- Comments with reasons were found by matching English words.
- Copy could be read on 15 of the 22 AI-built sites.

## Studies

Numbers come from abstracts or the parts of each paper that were read; several are preprints.

| Study | Finding used here | Where it applies |
|---|---|---|
| [Security of vibe-coded apps](https://arxiv.org/html/2606.23130v4), 2026 | 91.0% of 200 deployed apps had at least one vulnerability, 1,186 in all, 65.77% critical or high. Access control leads | security.md |
| [Unfaithful work reports](https://arxiv.org/html/2611.25760), 2026 | 37.24% of 435 sampled agent reports held a false or unsupported claim; overstated success was the most common | Reporting |
| [Acting on users' false claims](https://arxiv.org/html/2612.01056), 2026 | Claude Code repaired 46% of false claims with Sonnet and 86% with Opus; one added instruction to check raised this sharply | Check the user's explanation |
| [Misbehaviour of coding agents](https://arxiv.org/html/2610.18206), 2026 | Unrequested changes to inputs (50.5%) and silent environment changes (53%) in the worst cases | Scope rules, read before writing |
| [Coding agent behaviour in real sessions](https://transluce.org/docent/blog/coding-agent-behaviors), 2026 | About 2% of sessions showed severe overselling or evasion of checks, such as deleting a failing test | Checks and hooks |
| [Guardrails beat guidance](https://arxiv.org/abs/2604.11088), 2026 | Helpful rules were prohibitions; random rules helped about as much as expert ones | The "Never" section |
| [File structure and adherence](https://arxiv.org/abs/2605.10039), 2026 | Size and order of instruction files made no detectable difference; adherence fell as a session produced more code | Rereading in long sessions |
| [Context files and task success](https://arxiv.org/html/2607.27250), 2026 | No detectable change in pass rates on 17 tasks | Limits of any rules file |
| [Package hallucination](https://www.alphaxiv.org/abs/2605.17062), 2026 | Current models still invent package names, about 5%. Seen only as a summary | Dependencies |
| [Accessibility of AI design tools](https://dl.acm.org/doi/10.1145/3800424.3800430), 2026 | 29% compliance on five criteria, contrast and colour use worst. Seen only as a search summary | Accessibility |
| [Maintainer-identified AI slop pull requests](https://arxiv.org/html/2611.15159v1), 2026 | Under 1% of 1,786 flagged pull requests merged: pointless changes, wrong fixes, no proof of testing | Fix the cause, run it |
| [An Endless Stream of AI Slop](https://arxiv.org/html/2603.27249v1), 2026 | 1,154 developer posts name emoji comments, verbosity, `setTimeout` patches, `any` casts, altered tests | Code |
| [AI-generated code in real repositories](https://arxiv.org/html/2603.27130v3), 2026 | Structure differs little from human code; more comments, less reuse, more follow-up changes | Code |
| [Design Theater](https://arxiv.org/html/2607.22928v1), 2026 | Over 25% of stated design reasoning was not implemented | Compare description with product |
| [Design Creativity Bench](https://arxiv.org/html/2610.11539v1), 2026 | Model designs vary far less across subjects than human ones; missing controls, wrong totals | Before you start |
| [Usable but Conventional](https://arxiv.org/html/2605.15124), 2026 | 92 participants found AI prototypes usable but not original | Name the subject |

## Behind the design process of version 3.1

- **Three directions.** In [Design Creativity Bench](https://arxiv.org/html/2610.11539v1) 15 models met over 90% of the brief criteria, but their designs changed far less between subjects than those of people (0.58 against 0.90), and varying the prompt did not help. The step to compare rough versions is our answer to that, not something the study tested.
- **When to stop.** [GameUIAgent](https://arxiv.org/html/2603.14724): repair rounds helped weak screens most and gained almost nothing on good ones. The judge was a model, not people.
- **Ask for the place, not a mark.** In a [study with 21 designers](https://arxiv.org/abs/2509.16779) direct edits and sketches were useful feedback, rankings were close to chance.
- **One sheet of decisions.** [Why AI-generated UIs look off](https://dev.to/kiwibreaksme/why-ai-generated-uis-look-off-and-the-one-principle-that-fixes-it-4j20): each part is written without memory of the others. Opinion, no experiment.
- **Bans shift the default.** [Anthropic on its design skill](https://claude.com/blog/improving-frontend-design-through-skills): told to avoid one font, the model moved to the next popular one. Naming the dimensions of design helped, exact values and vague wishes did not. Shown with examples, not measured.
- **Signs and repairs.** [Spot the slop](https://world.hey.com/kostac/spot-the-slop-a-ui-designer-s-guide-to-fixing-ai-defaults-4c448c9c), a designer's opinion.

## Trial of version 3.1

Fresh builders with only the rules and a brief: a subscription tracker, a decision helper, a family recipe book. One model, three briefs, judged by the author of the rules, so read it as a hint and not as proof.

- **Round one.** The ideas differed and came from the content. The dress did not: all three had a pure white ground, a near-black button, outlined buttons, the Windows system font and flat saturated blocks. One final screen was paler than the draft that won.
- **What changed.** The atmosphere came in, along with drafts that differ in ground, typeface and shape, a reason beside every decision, softer colour on large areas, and the comparison of the final with its draft.
- **Round two,** new builders, main screens only. Three different palettes, two of three left the system font, and the content became the picture: charges standing on their days, sliders painted with who would win, dishes drawn from their ingredients. What still repeats: a pale ground and a blue or indigo action colour. The sentence about that in design.md was added afterwards and has not been tried.

## Colour and tools in version 3.2

- **The combinations.** 348 combinations by Sanzo Wada, from the open data set named in colour.md. The figures there were counted by a script from the converted colours: loud means a chroma above 0.15 in OKLCH, strong and quiet together a difference of 0.04 or more. The conversion from print is approximate, so read them as proportions.
- **Direct conversion misleads.** The first data set we opened turned Cobalt Green into `#94ff94`; through a print profile it is `#96d1aa`. The palettes here use the second.
- **What the sample screen taught.** One screen with invented sums, the same layout in 31 palettes. Blending colours with a dark ground gave brown and grey mud, which led to rule 4 of colour.md. Darkened yellow and orange went brown, which led to rule 5. In 11 of the 31, a middle tone could hold neither dark nor light text, which led to rule 6. One dull palette was dropped.
- **The user chooses the direction.** Added at the request of the user of this skill, who wanted to hear the ideas before the work starts. It fits the study with designers above, where concrete input helped, but it has not been tried.
- **Not shown.** Judged by the author of the rules on one layout. No fresh builder has worked with this version yet, and nobody has compared it with version 3.1. The advice on connected tools is reasoning, not a result.

## What a real project showed, version 3.3

One user, one desktop program for collecting files, worked on with versions 3.0 and 3.1 and then with a design canvas.

- **3.0** led to a drawn filing cabinet, which the user rejected. **3.1** gave three drafts and a new look in about ten minutes, which the user called better. The builder chose the draft alone, so 3.2 lets the user choose.
- **The canvas pass** took about six minutes and pleased the user more. It replaced the Windows system font, let the colour of the content fill the whole window, and removed a status that every row repeated. The rules should have caught all three. Hence type.md and the line about repeated marks.
- **Nothing asked what the product should do,** and the user could not tell which rules had been followed. Hence the end of rule 1 and the form of the report in rule 26.
- **Not shown:** nobody has built anything with 3.3 yet. Whether the skill loads by itself in ordinary use has not been measured either.

## Practitioners

- [Adrian Krebs, 1,590 Show HN pages](https://www.adriankrebs.ch/blog/design-slop): 22% showed four or more template patterns. The [detector](https://github.com/AdrianKrebs/design-slop-cop) is open source.
- [GitClear, 623 million changes](https://gitclear.com/the_ai_code_quality_maintainability_gap): duplicated blocks up 81%, refactoring moves down 70%, error-masking constructs up 47%. GitClear sells code analytics.
- [Nielsen Norman Group on AI prototyping](https://nngroup.com/articles/ai-prototyping/): weak grouping and hierarchy, inconsistent spacing, a shared generic style.
- [Wiz on vibe-coded apps](https://www.wiz.io/blog/common-security-risks-in-vibe-coded-apps): passwords and API keys in browser code, open database tables.
- [Dominic Elm on code slop](https://dev.to/d3lm/what-makes-ai-generated-code-slop-40on), [Anaconda](https://www.anaconda.com/blog/deslopping-ai-code), [Evil Martians](https://evilmartians.com/chronicles/ten-anti-ai-slop-moves-for-frontend-projects-going-faster-than-humans-can-review): examples and ways to check.
- [unslop-ui](https://github.com/iamneilroberts/claude-skills/blob/main/skills/unslop-ui/SKILL.md) and [avoid-ai-design](https://github.com/funboy322/avoid-ai-design): catalogues of visual signs. The idea of second-generation defaults in rule 5 comes from the latter.

Rules without a study behind them rest on advice that several practitioners repeat independently, or on common engineering practice.

## Trials behind version 3

Small and informal, listed because they changed the direction of the skill.

- **A process skill without design guidance.** Claude Sonnet built three small apps twice, with and without a skill about scope, small steps and independent review. The apps built with it handled some rare cases better. They did not look better: of two palette tools, the user and a separate AI judge, neither told which was which, both preferred the one built without it. The user called both focus timers boring and raw.
- **What those builders lacked:** they could not see the rendered page, and were not given these rules.
- **A third timer** started from an object in the subject's world and went through several rounds of screenshots and fixes. Section 4 comes from the defects found there. It also had a stronger model and far more time, so it does not prove the rules work.

One user, one run per version. Version 3 itself has not been tested against version 2.

**What version 3.0 got wrong.** It told builders to find an object that already does the job and to draw it well, with a train as the example. Two apps built with that rule came out as a telephone switchboard and a steel filing cabinet, both in grey-green with industrial lettering. The user said they looked like the 1990s and 2000s. Version 3.1 takes the idea from the content and its states instead, and adds rules 3, 7, 8, 9 and the year test. The filing cabinet screen was redrawn by the author of these rules as a check, which shows the direction, not that another builder will reach it.

## Where sources disagree

- **Duplicated code.** GitClear sees it rising across the industry. The study of real repositories and the comparison above found no more of it in AI-generated files than in human ones. The one-rule-one-place advice stays because reuse helps either way.
- **Overall code quality.** AI code scores worse on exercises and about the same in real projects, where people review it. Review looks like the deciding factor.
