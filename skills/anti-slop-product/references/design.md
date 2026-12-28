# Design

These notes describe how to arrive at a design, not what it should look like. If two products built with them look alike, they were used wrongly.

For a small change inside an existing design, use only "The parts" and "Looking at it".

## 1. What kind of thing is it?

This decides where the character lives. Decide it first, because models give every kind the same treatment.

| Kind | People want | Character lives in |
|---|---|---|
| Tool used all day | speed, calm, much on one screen | how it shows its content, precision, small responses |
| App opened for a minute | one answer at a glance | one large element that changes with the answer |
| Reading and learning | comfort, a place to stop and return | type, pace, illustrations that explain |
| Shop, site, presentation | to see the thing and trust it | real pictures, composition, voice |
| Game or ambient screen | another place | the picture, light, sound |

## 2. From material to idea

A few lines before any layout:

- **Material:** one true example of what the product is made of.
- **States and changes:** new, late, missing, growing, done. How could the item itself show each, without a label?
- **Relations:** what connects, repeats, compares or runs out?
- **In one sentence:** what will a person tell a friend they saw?

- **Atmosphere:** where and when is it used, and how should it feel there? Say it in a few plain words that would be wrong for another product: "a platform at seven in the morning, half asleep, one glance and gone", not "modern and clean".

Good ideas sit in the second and third line. The atmosphere decides how the idea is dressed. The subject's world gives words, real names and perhaps a colour. It does not give furniture.

Examples in this skill are examples. If your idea resembles one, take another.

## 3. Three directions, chosen with the user

**First in words.** For anything new, and for a redesign, stop before the code and give the user three ideas. Each takes a few lines without technical terms:

- a short name
- the thought behind it, and what is on the main screen
- how it feels: ground, light, colours, mood
- what it is good at and what it costs

The three differ in concept, not only in colour. Say which one you would take and why. Then ask one question: which one, or a mix? Offer to sketch all three quickly, so that they can choose by looking.

**Then in pictures, if they want them.** One small picture or one page of the app for each, shown together, with the same content. Minutes, not hours: nothing has to work yet. Say that these are sketches.

Do not ask when the change is small, the user already described the look, or told you to decide. If nobody can answer, choose yourself, say what you chose and go on. After the choice, do not reopen it without a reason.

### Making the three sketches

Asked for a design, a model returns nearly the same one each time, and rewording the request does not change that. So make the difference on purpose.

Build the main screen three times, roughly, with the same real content: one for each idea, or the chosen idea in three atmospheres. In the second case the composition may stay. Between any two, at least four of these must differ, and the last three always do:

- **Composition:** one thing fills the screen, a list with a detail, a map or timeline, a flowing page.
- **What is biggest:** a picture, a number, a sentence, the whole set at once.
- **Density:** airy, medium, packed.
- **Type:** quiet, large and expressive, bookish, round and friendly, narrow and quick.
- **Ground and light:** tinted, coloured, dark, lit by the content, soft gradient, white for a reason.
- **Colour and shape:** soft or saturated, few or many, round or strict, flat or with depth.

Another accent colour is not another direction. Put the three screenshots next to each other and choose by: is the answer visible in a second, is the content the hero, would someone remember it, does it look current? Take the best part of the losers. Unless they left the choice to you, show the three to the user and ask which place on which one they like.

If a design canvas is connected, draw the three there, side by side. Otherwise three simple pages do the same job.

Rough means one screen, no settings, no extra states. It does not mean bare: a draft without its own ground, typeface and shapes cannot be compared.

Then finish the winner without losing it. What made it win, its size, colour or nerve, stays at least as strong in the final screen.

## 4. The decision sheet

Parts drift apart because each is styled when its turn comes. Write the decisions once, as variables in the code, before the second screen. Next to each line stands a reason from this product. "Clean", "neutral" and "readable" fit every product, so they are not reasons.

- type: families, up to six sizes, weights
- spacing: one step and its multiples
- radii: up to three, plus the rule for nesting
- greys: up to five, tinted towards one side, warm or cool
- colour: one for action, one for each state, nothing without a job
- depth: up to two shadows, one light source
- motion: two durations and one curve

Everything uses the sheet. A value outside it is either a mistake or a new decision that belongs on it.

## 5. The parts

**Typeface.** Compare two or three on real words, at the real size, in every language of the product, and say why one won. Titles are clearly larger than text, tighter, with line height near 1.1. Text is 15 to 17 px or more, side notes at least 13, line height near 1.45, no thin weights. Figures in columns have equal width. Check the gaps between large letters and digits by eye. The system font gives every product the same voice. It suits a quiet tool; where type carries the character, propose one named free typeface and ask for the download. The program carries the file and its licence. Without a download, look through all installed families, not only the default one.

**Background.** Chosen, not left over. It carries more of the atmosphere than any other part, because it is the largest. It can be plain, tinted, coloured, or take light from the user's own content. Pure white is a choice like any other and needs its reason. So is a pale cool tint with a blue button, the next place models go when white is taken. [colour.md](colour.md) has grounds that are neither. Text on it passes the contrast check at its brightest and its darkest place.

**Panels.** A panel says "this is separate". If a gap and a heading say it, drop the panel. Pictures, text and lists can lie on the ground. An inner corner equals the outer radius minus the padding.

**Buttons and fields.** One strong button on a screen (where the main action is a slider, a search or the content itself, that is the strong thing and no button is needed), the rest quiet but still recognisable. Quiet can be a soft fill, a tint of the ground, a shape or a clear underline. An outline around every one of them turns the screen into a wireframe. The strong button takes its colour from the product's palette; near-black is what remains when nobody picked one. Equal rank means equal height and shape. Design hover, pressed, focus and disabled. The label answers the question the text asks. An action or a question sits where its item is, not in a box at the top.

**Large areas of colour.** The larger the area, the softer the colour. Soften by lightness and strength, not by mixing in another colour. Full strength is for small things and for one large field at most. Several colours side by side share a similar lightness and strength, so that none shouts. Text on them is tinted towards them, not plain white or black everywhere. Colour that belongs to the content and colour for the action must not be confused: give the action a shape and a place of its own.

**Icons.** One family, one line weight. Use one where it is faster to recognise than a word, otherwise use the word.

**Motion.** It shows where something came from or went. A press answers at once. Things arrive fast and settle softly, in under about 300 ms, and can be interrupted. Nothing pulses or floats only to look alive. Respect the reduced-motion setting.

**Content.** Use real or believable samples: long names, short names, two languages, one missing. Stand-in pictures should look like what will be there. A design judged on clip art or "Lorem ipsum" has not been judged.

## 6. What gives it away

Do not only delete these. Each marks a decision nobody made, and a ban alone brings the next default.

| Looks generated | Decide instead |
|---|---|
| Every block in the same rounded box | what is separate, and what can lie free |
| Violet to blue gradient, glow, coloured edge on cards | which colour has which job |
| Everything centred and equally heavy | what is first, and make it much bigger |
| Row of figures, row of three features | which one matters to this person now |
| Small icons in tinted squares, emoji | the real thing, or a word |
| Same fade-in on everything | which one change deserves motion |
| Slogans | what it does, in the user's words |
| Pure white, near-black button, thin outlines on the rest, system font in bold | the atmosphere, then ground, shapes and typeface from it |
| Flat saturated blocks with white bold text | how soft, how deep, which one may be loud |

| Looks old | Decide instead |
|---|---|
| Imitated metal, paper, wood, glass buttons | what the object told the user, shown by content |
| Bevels, inner shadows, dark outlines, thick bars | space and size |
| Industrial, condensed or typewriter lettering for ordinary text | a typeface made for screens |
| A table grid as the only way to see things that have a picture | the picture, and a list for large amounts |
| Muddy grey-green, grey-blue, brown everywhere | a clean ground, colour from content |

## 7. Looking at it

Name places, not moods. "The digits touch" can be fixed, "needs polish" cannot.

1. What do I see first, and is it the right thing?
2. Which part is the weakest? Redraw it or remove it.
3. Where is text hard to read, touching, cut off, or empty by accident?
4. Which box, line or label can go without losing meaning?
5. Is anything here only because such pages usually have it?
6. Which value is not on the decision sheet?
7. Which three words would a stranger use for the atmosphere? Compare them with yours.

Keep the best version so far and compare each round with it. Rounds help most while the screen is weak. When a round finds only trifles, stop: more passes add decoration. If two rounds do not lift it, the direction is wrong, so return to the three.

Take the picture after the animations have ended. Look at the first screen, a full one, an empty one, and one with a thousand items.

## 8. When the user is not happy

Ask for the place, not a mark: "which spot bothers you?" A concrete spot helps far more than a rating.

- **"Boring":** no idea. Return to states and relations. Do not add effects.
- **"Old":** imitation. Remove it and let the content say the same. Do not repaint it.
- **"Looks like AI":** nobody decided. Go through both tables above.
- **"Can it be better?":** take away before adding, then improve the weakest part and the one memorable thing.
