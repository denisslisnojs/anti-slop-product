# Anti-slop product

A Claude Code skill for software that should not read as AI slop. A short core of 26 rules, mostly hard limits, plus separate notes on interface and accessibility, copy, security, and code and reporting, which Claude reads when the work calls for them.

The rules share one idea: slop starts where nobody made a decision.

## What the comparison showed

Before writing the rules I had Claude compare 22 AI-built sites with 22 products from established teams, using the same script on each.

| Sign | AI-built | Established teams |
|---|---|---|
| No large image or product screen | 15 of 22 | 1 of 22 |
| Common free or system typeface in the heading | 19 of 22 | 7 of 22 |
| Grid of identical icon cards | 12 of 22 | 3 of 22 |
| Purple accent | 3 of 22 | 7 of 22 |
| Glass blur | 12 of 22 | 12 of 22 |

The usual suspects, purple and glass, did not tell the groups apart. Missing substance did. Two unrelated AI-built products even had testimonials from the same three invented people.

The sample is small, and it sets individuals against funded companies, so treat the numbers as direction. The code comparison, the sources and the limits are in [evidence.md](skills/anti-slop-product/references/evidence.md).

## Install

In Claude Code:

```
/plugin marketplace add denisslisnojs/anti-slop-product
/plugin install anti-slop-product@anti-slop-product
```

Or copy the folder `skills/anti-slop-product` into `~/.claude/skills/`.

## Use

Claude loads the skill by itself when you build or review an interface or a larger piece of code. You can also ask for it:

- "Build a booking page for my studio, follow the anti-slop rules."
- "Review this project against the anti-slop rules. Do not change anything."

What you ask for always outranks the rules. If you want purple, you get purple.

## What it does not do

- It does not detect whether AI made something.
- It does not run a scanner. For automatic checks of a page, try [design-slop-cop](https://github.com/AdrianKrebs/design-slop-cop).
- Its effect on finished products has not been measured yet. Studies of instruction files mostly find small or no gains in task success, so keep tests, linters and permissions for what must not break.
- The security notes are a minimum, not an audit.

## Credits

The rules and the research were written with Claude. They build on the studies and articles listed in [evidence.md](skills/anti-slop-product/references/evidence.md), including the skills [unslop-ui](https://github.com/iamneilroberts/claude-skills/blob/main/skills/unslop-ui/SKILL.md) and [avoid-ai-design](https://github.com/funboy322/avoid-ai-design).

[MIT License](LICENSE)
