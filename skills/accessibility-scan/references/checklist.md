# Scan checklist

Each item names the WCAG 2.2 success criterion (SC). The same criterion maps to EN 301 549 clause 9.x.x.x (for example, SC 1.1.1 = clause 9.1.1.1) and to the aligned requirement of ABNT NBR 17225. "New in 2.2" marks criteria that laws based on WCAG 2.1 do not require yet: report them as best practice that closes a gap, unless the jurisdiction already requires 2.2.

## 1. Page and structure
- `lang` on `<html>` (SC 3.1.1); `lang` on passages in another language (SC 3.1.2).
- A unique, descriptive `<title>` (SC 2.4.2).
- **Landmarks:** `<header>`, `<nav>` (labeled if more than one), `<main>`, `<footer>` (SC 1.3.1).
- **Headings:** one `<h1>`, with no skipped levels (SC 1.3.1, 2.4.6).
- **"Skip to main content"** as the first focusable element, visible on focus (SC 2.4.1).
- **DOM order = reading order = focus order:** no positive `tabindex`, and no CSS `order` or `row-reverse` changing meaning (SC 1.3.2, 2.4.3).
- **Real lists and data tables** (`<th scope>`); no layout tables (SC 1.3.1).

## 2. Images, icons and media
- **Informative images:** an `alt` that says what matters (SC 1.1.1). Decorative images: `alt=""` or `aria-hidden="true"`.
- **Icon next to text with the same meaning:** the icon is hidden from assistive technology (no double reading).
- **Icon-only buttons and links:** a specific accessible name ("Copy link to product X", not "Copy").
- **Text in images:** avoided, or reproduced in full (SC 1.4.5).
- **Video:**
  - captions (SC 1.2.2);
  - audio description, or a full text alternative (SC 1.2.3, 1.2.5);
  - live captions for live video (SC 1.2.4).
  - Brazil: consider a Libras window or VLibras.
- **No autoplay audio over 3 seconds without a control** (SC 1.4.2).

## 3. Names, labels and text
- **Every field has a visible `<label>`** (SC 1.3.1, 3.3.2). A placeholder is not a label.
- **The accessible name contains the visible text** (SC 2.5.3).
- **Link and button text says where it goes or what it does** (SC 2.4.4); no lone "click here" or "read more".
- **Nothing depends only on color, shape, sound or position** (SC 1.3.3, 1.4.1).
- **Consistent navigation and identification** across pages (SC 3.2.3, 3.2.4); help in the same place (SC 3.2.6, new in 2.2).

## 4. Keyboard and focus
- **Everything works with the keyboard** (SC 2.1.1).
- **No keyboard trap** (SC 2.1.2).
- **Single-key shortcuts** can be turned off or remapped (SC 2.1.4).
- **Visible focus** (SC 2.4.7).
- **Focus never hidden** behind sticky headers or floating widgets (SC 2.4.11, new in 2.2).
- **Focus indicator contrast** of at least 3:1 (SC 1.4.11).
- **Screen changes in single-page apps** move the focus to the new `<h1>`.
- **Modal dialogs:**
  - prefer `<dialog>` with `showModal()`;
  - focus goes in and stays in;
  - Esc closes;
  - focus returns to the trigger.
- **Dragging always has an alternative** (SC 2.5.7, new in 2.2).
- **Pointer actions complete on release** (SC 2.5.2).
- **Target size** of at least 24×24 px (SC 2.5.8, new in 2.2); house goal 44×44 px (SC 2.5.5 AAA).

## 5. Dynamic components (APG patterns)
- **Tabs:**
  - `tablist`, `tab` and `tabpanel`;
  - `aria-selected`;
  - arrow keys move between tabs, Home and End go to the first and last.
- **Accordions and disclosures:** a button inside a heading, with `aria-expanded` and `aria-controls`.
- **Toggles:** `aria-pressed` (or a changing visible label, never both).
- **Status messages:**
  - an `aria-live="polite"` region present from page load (SC 4.1.3);
  - `assertive` or `role="alert"` only for blocking errors.
- **Every custom control** exposes its name, role and state (SC 4.1.2).
- **No `alert()`, `confirm()` or `prompt()`.**

## 6. Forms
- **Required fields** stated in the label and set with `required`.
- **Errors** identified in text (SC 3.3.1), with a suggested fix (SC 3.3.3):
  - linked to the field with `aria-describedby`;
  - `aria-invalid="true"`;
  - focus moved to the first error.
- **Legal, financial or data submissions** can be reviewed, confirmed or reversed (SC 3.3.4).
- **`autocomplete` on personal data fields** (SC 1.3.5).
- **No asking again for data already entered** in the same process (SC 3.3.7, new in 2.2).
- **Login without cognitive tests:** pasting passwords allowed, password managers work, and an alternative to visual CAPTCHA (SC 3.3.8, new in 2.2).
- **No change of context on focus or input** by itself (SC 3.2.1, 3.2.2).

## 7. Visual
- **Text contrast:**
  - 4.5:1, or 3:1 for large text (SC 1.4.3);
  - house goal 7:1 (SC 1.4.6 AAA).
  - Always computed with the WCAG relative luminance formula, never estimated.
- **Non-text contrast:** 3:1 for field borders, icons and focus (SC 1.4.11).
- **Zoom:** 200% without loss (SC 1.4.4).
- **Reflow:** 320 px wide without horizontal scrolling (SC 1.4.10).
- **Text spacing** adjustable: line height 1.5, paragraphs 2×, letters 0.12 em, words 0.16 em (SC 1.4.12).
- **Content on hover or focus** can be dismissed and hovered over, and persists (SC 1.4.13).
- **Sizes in `rem`;** body text at least 16 px.
- **Dark and light themes,** both with checked contrast.

## 8. Motion, time and seizures
- **No more than 3 flashes per second** (SC 2.3.1).
- **Anything moving, blinking or auto-updating** can be paused (SC 2.2.2).
- **`prefers-reduced-motion` respected** (SC 2.3.3 AAA, best practice everywhere).
- **Time limits** can be adjusted or turned off (SC 2.2.1).

## 9. Cognitive and language
- **Plain language,** short sentences, one task per screen, explained jargon (SC 3.1.5 AAA, best practice).
- **Predictable layout:** few elements, no competing animations.

## 10. Beyond WCAG
- **Accessibility statement and feedback channel:** required for EU public sector sites; best practice everywhere.
- **VLibras or Libras options** for Brazilian audiences.
- **Documents (PDF and others) linked from the site:**
  - tagged;
  - with a reading order;
  - with alt text on images;
  - or an accessible HTML version offered.
- **No accessibility "overlays":** they do not fix the code and often interfere with screen readers. VLibras is not an overlay.
- **Automated tools** (axe-core, Lighthouse, WAVE) find about a third of the problems: never conclude "accessible" from them alone.

## 11. Android apps and screen reader add-ons
- **Android (TalkBack):**
  - every control has a name (visible label or `contentDescription`);
  - decorative images use `importantForAccessibility="no"`;
  - 48 dp targets and a logical focus order;
  - headings marked with `accessibilityHeading`;
  - prefer live regions over `announceForAccessibility`.
  - Brazil: ABNT NBR 17060. EU: EN 301 549, chapter 11.
- **NVDA add-ons:**
  - short, translatable messages (`ui.message` with `_()`);
  - shortcuts that do not clash with NVDA's own;
  - every field labeled in settings dialogs (`guiHelper`).
