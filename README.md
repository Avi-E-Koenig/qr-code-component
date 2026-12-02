# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![QR code component card at desktop width](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/qr-code-component-using-semantic-html-css-grid-and-figma-tokens-Z5rCPua5Oe)
- Repository: [GitHub](https://github.com/Avi-E-Koenig/qr-code-component)
- Live Site URL: [avi-e-koenig.github.io/qr-code-component](https://avi-e-koenig.github.io/qr-code-component/)

## My process

Values were taken from the Figma file (colors, text presets, spacing scale, radii, shadow) rather than estimated from the JPGs, then verified by measuring the rendered card against the Figma frame at 1440px, 375px and 320px.

### Built with

- Semantic HTML5 markup (`main` → `article`, single `h1`)
- CSS custom properties mirroring the Figma design tokens
- Flexbox (page layout) and CSS Grid (card layout)
- Fluid sizing with `min()` and `rem` units
- No frameworks or build step

### What I learned

**Tokens map 1:1 from Figma to custom properties.** The design system names (`spacing/200`, `text-preset-1`, …) translate directly, which keeps the stylesheet readable and makes later changes trivial:

```css
:root {
  --space-200: 1rem; /* 16px */
  --space-300: 1.5rem; /* 24px */
  --space-500: 2.5rem; /* 40px */
}
```

**One line for a fluid card.** The card is 320px in the design but must not overflow a 320px viewport with page padding, so it shrinks instead of using a fixed width plus media query:

```css
.card {
  width: min(100%, 20rem);
}
```

**Intrinsic image size prevents layout shift.** Adding `width`/`height` attributes to the QR image lets the browser reserve space before the PNG loads, while `max-width: 100%; height: auto` keeps it responsive.

**True centering with an attribution footer.** The Figma frame has no footer, so the card sits dead-centre at y≈230px. My first version rendered ~23px higher, because the card was centred in the space _above_ the footer (`grid-template-rows: 1fr auto`). An absolutely positioned footer would fix that, but could overlap the card on short viewports. Instead, an empty `body::before` spacer and the footer now both use `flex: 1 0 0`: they grow equally, so the card is centred in the viewport, and on short screens the spacer collapses to nothing while the footer keeps its height.

### Continued development

- Automated accessibility checks (axe) as part of the workflow rather than manual contrast calculations.
- Visual regression against the design frames for the larger, multi-state challenges ahead.

### Useful resources

- [MDN – `min()`](https://developer.mozilla.org/en-US/docs/Web/CSS/min) - Fluid widths without media queries.
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) - Verifying the palette meets WCAG AA (lowest pair: slate-500 on white, 4.57:1).

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the structure and reviewed the result; Claude drafted the markup and CSS, pulled exact values from the Figma file, and ran the checks.
- Verification was tool-driven: screenshots at 1440/375/320px, a computed-geometry comparison against the Figma frame (card 320×499, image 288×288), and WCAG contrast calculations for every text/background pair.
- What worked well: measuring the build against design tokens caught nothing missing, which made review fast. What I'd watch: generated code still needs a human check for semantics — e.g. choosing `article` + `h1` for a standalone card.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
