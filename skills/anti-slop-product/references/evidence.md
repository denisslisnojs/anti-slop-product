# Evidence

Collected on 27 December 2026. Two small comparisons made for this skill, plus published studies and practitioners' write-ups. Read the limits before quoting any number.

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

- Frames were removed from a row of options to avoid identical boxes. The options then looked like plain text, with an underline only on hover. Rules 6 and 15 now cover this.
- The project had 4,107 passing checks. Four faults were put into copies of the code, and two went unnoticed, including serious warnings shown in the mild colour. Rule 35 now covers this.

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

| Study | Finding used here | Rules |
|---|---|---|
| [Maintainer-identified AI slop pull requests](https://arxiv.org/html/2611.15159v1), 2026 | 1,786 pull requests flagged as slop, under 1% merged. Reasons include pointless changes, wrong fixes, missing proof of testing and problems that never occur | 28, 31, 34 |
| [An Endless Stream of AI Slop](https://arxiv.org/html/2603.27249v1), 2026 | 1,154 developer posts. Signs named: emoji and step-by-step comments, verbosity, `setTimeout` patches, `any` casts, altered tests | 14, 23, 28 |
| [AI-generated code in real repositories](https://arxiv.org/html/2603.27130v3), 2026 | Structure differs little from human code. More comments, less reuse across files, more follow-up changes after 30 to 90 days | 23, 24 |
| [Design Theater](https://arxiv.org/html/2607.22928v1), 2026 | 120 interfaces from five tools. Over 25% of stated design reasoning was not implemented, 34% for functional requirements | 15, 16 |
| [Design Creativity Bench](https://arxiv.org/html/2610.11539v1), 2026 | When the subject changes, model designs differ by 0.581 and human ones by 0.902. Common failures: missing controls, totals that do not match | 3, 15, 18 |
| [Usable but Conventional](https://arxiv.org/html/2605.15124), 2026 | 92 participants found AI prototypes usable but not original | 1 |
| [Smells of LLM-generated code](https://arxiv.org/html/2510.03029), 2025 | 63% more code smells than reference solutions. The models tested are old | 25 |
| [Cognitive debt](https://arxiv.org/html/2610.37888), 2026 | Teams end up with code whose workings and reasons nobody holds | 38 |
| [Vibe coding literature review](https://arxiv.org/html/2607.21652), 2026 | Evidence on long-term maintainability is still weak | context |

## Practitioners

- [Adrian Krebs, 1,590 Show HN pages](https://www.adriankrebs.ch/blog/design-slop): 22% showed four or more template patterns. The [detector](https://github.com/AdrianKrebs/design-slop-cop) is open source.
- [GitClear, 623 million changes](https://gitclear.com/the_ai_code_quality_maintainability_gap): duplicated blocks up 81%, refactoring moves down 70%, error-masking constructs up 47%. GitClear sells code analytics.
- [Nielsen Norman Group on AI prototyping](https://nngroup.com/articles/ai-prototyping/): weak grouping and hierarchy, inconsistent spacing, a shared generic style.
- [Wiz on vibe-coded apps](https://www.wiz.io/blog/common-security-risks-in-vibe-coded-apps): passwords and API keys in browser code, open database tables.
- [Dominic Elm on code slop](https://dev.to/d3lm/what-makes-ai-generated-code-slop-40on), [Anaconda](https://www.anaconda.com/blog/deslopping-ai-code), [Evil Martians](https://evilmartians.com/chronicles/ten-anti-ai-slop-moves-for-frontend-projects-going-faster-than-humans-can-review): examples and ways to check.
- [unslop-ui](https://github.com/iamneilroberts/claude-skills/blob/main/skills/unslop-ui/SKILL.md) and [avoid-ai-design](https://github.com/funboy322/avoid-ai-design): catalogues of visual signs. The idea of second-generation defaults in rule 4 comes from the latter.

Rules without a study behind them rest on advice that several practitioners repeat independently, or on common engineering practice.

## Where sources disagree

- **Duplicated code.** GitClear sees it rising across the industry. The study of real repositories and the comparison above found no more of it in AI-generated files than in human ones. Rule 24 stays because reuse helps either way.
- **Overall code quality.** AI code scores worse on exercises and about the same in real projects, where people review it. Review looks like the deciding factor.
