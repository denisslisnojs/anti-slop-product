# Interface and usability

The look is in [design.md](design.md). This file is about using it.

## Structure

- Open with the question the person came to answer. With several questions, the most important one gets the largest type. Repeat a figure on one screen only where it answers another question or the first has scrolled away.
- One main action per screen, and it is the most visible one.
- Buttons say what happens ("Delete 3 files"), not "OK" or "Submit".

## Comfort

- Count the presses for the most frequent task, then remove one.
- Remember what the person chose last time.
- Put a result where the eye already is. A message far from the button gets missed.
- Say what will happen before a surprising step, and offer undo after it.
- A keyboard shortcut for the main action on a computer, shown on the button or in its tooltip; the main button within reach of a thumb on a phone.
- Explain with the interface itself. If a screen needs a tutorial, simplify the screen.

## Controls

- Options that look like plain text until the pointer is over them fail on a phone, where there is no hover. When you remove a frame, keep whatever told people the item can be pressed.
- Touch targets at least 24×24 px, with room between them; aim for 44 px for the main actions.
- No dead links and no "coming soon" sections nobody asked for.

## States

Build and look at each one: empty, first use, loading, error, partial data, offline, zero, one, a thousand rows, very long text and names, double click on submit, the back button, a reload in the middle.

## Forms

- A visible label on every field. A placeholder is not a label.
- A mistake never clears what was typed. The message sits next to the field and says how to fix it.
- Accept the formats people actually type (spaces in numbers, different date orders) and set the right input type and autocomplete.
- Destructive actions can be undone, or ask first and name what will be lost.

## Accessibility

AI-generated interfaces fail contrast and colour use most often. Measure; do not judge by eye.

- Text contrast at least 4.5:1, large text and control outlines 3:1. Check hover, disabled, placeholder and text over images.
- A second signal beside colour: text, icon or shape.
- Real elements: `button` for actions, `a` for links, headings in order, `label` tied to its field, `alt` that says what the image tells.
- Walk the main task with the keyboard only. Focus is always visible and lands somewhere sensible after a dialog closes.
- Set the page language. Check 200% zoom and a 360 px width: nothing is cut off and nothing scrolls sideways.
- After writing, run a checker (axe, Lighthouse, WAVE) if one is available. Asking for accessibility in a prompt is not a check.

## Speed

- A library for one effect or one function is not worth its weight. Use the platform.
- Images at the size they are shown, with width and height set, lazy below the fold.
- Ship only the font weights and components in use.
- Check once on a throttled connection. Nothing should jump as it loads.
