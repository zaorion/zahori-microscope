# Lived experience: what actually breaks for a blind NVDA user

Written from the daily experience of a blind person who uses NVDA on Windows and TalkBack on Android. Standards say what is required; this file says what hurts in practice. Many of these problems pass automated tests.

## The Zahori scale
- **1, accessible:** designed for everyone. Works with screen readers, has keyboard shortcuts, dark mode and alternatives such as sign language.
- **0, neutral:** usable, but the person has to adapt to the site, not the other way round.
- **−1, excluding:** for many people, simply unusable.

"Being able to use it is not the same as it being accessible": a building with stairs and no ramp does not become accessible because a wheelchair user can be carried in. "Nothing about us without us."

## What breaks most often
- **Floating elements:**
  - chat bubbles, WhatsApp buttons, cookie bars, sticky headers, newsletter pop-ups, auto-rotating carousels, menus that open on hover.
  - They are read out of order, steal or hide the focus, and add stops on every page.
  - If one is truly needed: put it at the end of the DOM, never trap focus, close it with Esc, give it a clear name, and never let it cover the focused element.
- **The same thing read twice:**
  - an icon plus visible text with the same meaning (the marketplace logo next to the word "OLX" is read "OLX OLX");
  - the icon must be `aria-hidden="true"` (or `alt=""`).
  - The same goes for a card where the image link and the title link go to the same place: one link, not two.
- **Too many stops:**
  - information that belongs together should be read in one go.
  - A price written as one sentence ("R$ 1,099, new from R$ 1,400") beats three separate blocks.
  - Visual styling can still separate them with `<span>`s.
- **`<del>` and `<s>`:** NVDA announces them as "deleted". For an old price, use a sentence ("was R$ 1,400") with visual strike-through via CSS.
- **Images:**
  - every informative image needs `alt`;
  - when a longer description is needed, or the image is a CSS background, add visually hidden text (`.sr-only`: position absolute, 1 px, clip), never `display:none`, which the screen reader also skips.
- **Changing screens in single-page apps:** if focus is not moved to the new `<h1>` (with `tabindex="-1"`), the user does not know anything changed.
- **Silent actions:** "Copied", "Added to cart", "Filter applied" must be announced through an `aria-live="polite"` region that exists from page load. Never `alert()`.
- **Custom controls built from `div`s:** no role, no name, no state, no keyboard. Native `<button>`, `<a href>`, `<input>`, `<select>`, `<details>` and `<dialog>` solve most of it.
- **Visible label different from the accessible name** (`aria-label` overriding visible text): voice control users say the visible word and nothing happens (WCAG 2.5.3).
- **QR codes or anything that needs a camera or eyesight:** always offer the code or link as copyable text.
- **Drag-only interactions:** always provide buttons as well.
- **Flashing and motion:**
  - more than 3 flashes per second can trigger seizures;
  - constant motion overwhelms people with ADHD, autism or vestibular disorders;
  - respect `prefers-reduced-motion` and give a pause button.
- **Dense, noisy layouts:**
  - dozens of banners, badges, carousels and offers before the content;
  - the screen reader user needs dozens of Tab presses to reach the product.
  - One main task per screen.
- **Low-contrast "elegant" grey text:** the house goal is 7:1 for body text, measured, not guessed.

## Patterns to avoid (real-world examples, from experience)
- **−1:**
  - everything is a gesture or an unlabeled icon;
  - autoplaying video;
  - no keyboard path.
  - (The desktop web of short-video apps is a typical case.)
- **0 or −1:**
  - huge marketplaces with crowded pages;
  - confusing reading order;
  - floating offers.
- **−1 with NVDA and TalkBack:**
  - block-based editors made of `contenteditable` without roles or labels;
  - drag handles and floating menus.
- **The model to follow is the opposite:**
  - native HTML;
  - few elements;
  - predictable menus;
  - keyboard shortcuts (as in webmail clients that offer them);
  - an Accessibility page with font size, theme and motion settings and a way to report barriers.
- **Dark theme by default with a light theme available**, both with checked contrast. Dark is not universal: some people with dyslexia or astigmatism read better on a soft light background, so offer both.

## How to test like a screen reader user (NVDA)
- **Browse mode keys:**
  - `H` jumps by heading and `1` to `6` by level;
  - `D` jumps by landmark;
  - `K` by link, `B` by button, `F` by form field;
  - `NVDA+F7` opens the elements list (headings, links, landmarks).
- **Tab and Shift+Tab** through every interactive element: is each one named, in a logical order, with a visible focus?
- **Focus mode:** `NVDA+Space` toggles it inside forms and widgets. Are the states announced (expanded, selected, pressed, invalid)?
- **Open and close every menu, dialog, accordion and tab panel with Enter, Space, Esc and the arrow keys.**
- **TalkBack on Android:**
  - swipe right reads in a logical order;
  - double tap activates;
  - every control has a name.
- When you cannot run a screen reader, reason from the accessibility tree (the role, name and state of each element) and say clearly that a real test with NVDA or TalkBack is still needed.
