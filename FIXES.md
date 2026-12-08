# FocusOrb stylesheet fixes

## 1. The page has no styles

- Cause: the `<link>` in the `<head>` pointed to `style/main.css`, but the folder is named `styles`. The browser got a 404 and loaded no stylesheet at all.
- Fix: change the path to `href="styles/main.css"`.

## 2. The main button lost its label

- Cause: `.hero a` (one class + one element) is more specific than `.cta` (one class), so it won and set the text color to `#7c3aed`, the same violet as the button background. The label only showed on hover because `.cta:hover` (class + pseudo-class) beats `.hero a`.
- Fix: remove the `.hero a` rule. The only link in the hero is the CTA, which `.cta` already styles.

## 3. The content spans edge to edge

- Cause: `.container` had `margin: 0 auto` but no width limit. A block with no `max-width` takes the full width, so auto margins have no space left to center it.
- Fix: add `max-width: 960px` to `.container`.

## 4. Cards and fields overflow to the right

- Cause: the reset said every element uses `border-box`, but the `box-sizing` line was missing. With the default `content-box`, `width: 100%` plus padding and border makes the box wider than its parent (DevTools box model: 100% + 2 × 1.25rem padding + 2 × 1px border).
- Fix: add `box-sizing: border-box` to the `*, *::before, *::after` reset.

## 5. The form card has the wrong border

- Cause: a typo, `bordr`, in `.waitlist-form fieldset`. The browser ignored the invalid property (shown struck out in DevTools), so the fieldset kept its default thick grey groove border.
- Fix: correct it to `border: 1px solid #e3e4ef`.

## 6. The consent checkbox drifts away from its sentence

- Cause: `.waitlist-form input` targets every input, including the checkbox, so the checkbox got `width: 100%`. Inside the flex `.consent` label it took all the available space and sat in the middle of it.
- Fix: narrow the selector to `.waitlist-form input:not([type="checkbox"])`.

## 7. Keyboard focus is invisible

- Cause: `*:focus { outline: none; }` removed the browser's focus ring from every element, and nothing replaced it.
- Fix: replace it with `:focus-visible { outline: 2px solid #7c3aed; outline-offset: 2px; }`. The violet ring shows for keyboard navigation, not for mouse clicks.
