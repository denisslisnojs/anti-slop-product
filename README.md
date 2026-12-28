# Anti-slop product

A Claude Code skill for software that should not look or feel like AI slop. Its weight is on design and usability, because that is what people notice first: take the idea from the product's own content, compare three rough directions, write the decisions down once, make it comfortable, then look at real screenshots and fix what is weak. A short floor covers readable code, security and honest reporting.

It says what it understood before it starts, offers typefaces for Latin and Cyrillic, and ends with a report you can check. It also has thirty colour combinations by the Japanese artist Sanzo Wada, checked for screens. It tells Claude to use the design tools you have connected, and has it offer you three ideas to choose from before it builds.

It has 26 rules and separate notes that Claude reads when the work calls for them. They share one idea: slop starts where nobody made a decision.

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
- Its effect has not been measured properly. A few small trials are described in the evidence file. Studies of instruction files mostly find small or no gains in task success, so keep tests, linters and permissions for what must not break.
- The security notes are a minimum, not an audit.

## Credits

The rules and the research were written with Claude. They build on the studies and articles listed in [evidence.md](skills/anti-slop-product/references/evidence.md), including the skills [unslop-ui](https://github.com/iamneilroberts/claude-skills/blob/main/skills/unslop-ui/SKILL.md) and [avoid-ai-design](https://github.com/funboy322/avoid-ai-design).

The colours come from Sanzo Wada through the open data sets of [Dain M. Blodorn Kim](https://github.com/dblodorn/sanzo-wada) and [Matt DesLauriers](https://github.com/mattdesl/dictionary-of-colour-combinations), see [THIRD_PARTY.md](THIRD_PARTY.md).

[MIT License](LICENSE)
