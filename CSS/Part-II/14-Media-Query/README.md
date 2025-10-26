# 📱 Media Query — Responsive Design with CSS

## Overview
Media queries are the cornerstone of responsive web design. They let you apply CSS rules conditionally based on the user's device characteristics — most commonly viewport width. This lesson covers what media queries are, how to choose breakpoints, the mobile-first approach, practical examples, and a hands-on Puppy Lover's Page project using media queries.

## 1.1 What is Media Query

Media queries are a CSS feature that allows style rules to be applied only when a device meets certain conditions. These conditions can be related to viewport width, height, resolution, orientation, aspect-ratio, and more. They enable responsive layouts that adapt to different screen sizes and device capabilities.

Basic syntax:

```css
/* Apply styles when viewport width is 800px or less */
@media (max-width: 800px) {
  .sidebar { display: none; }
}

/* Apply styles when viewport width is 801px or more */
@media (min-width: 801px) {
  .sidebar { display: block; }
}
```

Key points:
- Use `min-width` for mobile-first development.
- Use `max-width` for desktop-first or legacy patterns.
- Media queries can combine conditions with `and`, `,` (comma = or), and `not`.

## 1.2 Breakpoints

Breakpoints are viewport widths where your layout needs to change to remain usable and attractive. Choose breakpoints based on content needs, not device models.

Common examples:
- 320px — small phones
- 375px — larger phones
- 480px — small tablets / large phones (landscape)
- 768px — tablets
- 1024px — small laptops / large tablets
- 1200px+ — desktops

Guidelines:
- Prefer content-driven breakpoints: change layout when content breaks or looks cramped.
- Keep the number of breakpoints minimal to reduce complexity.
- Test across a range of screen sizes and real devices.

## 1.3 Defining Breakpoints for Different Screen Sizes

Mobile-first breakpoints (recommended):

```css
/* Base styles — mobile first */
.container { padding: 1rem; }

/* Tablet and up */
@media (min-width: 768px) {
  .container { padding: 2rem; }
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .container { max-width: 1200px; margin: 0 auto; }
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

High-density (retina) images and resolution queries:

```css
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
  /* High density screens - swap images or increase icon detail */
  .logo { background-image: url('/images/logo@2x.png'); }
}
```

Orientation queries:

```css
@media (orientation: landscape) {
  /* Landscape-specific styles */
}
```

Device feature queries (light/dark preference):

```css
@media (prefers-color-scheme: dark) {
  :root { --bg: #111; --fg: #eee; }
}
```

## 1.4 The Mobile-First Development Approach

Mobile-first means writing base styles targeting small screens first, then layering on enhancements for larger screens via `min-width` media queries. Benefits:
- Better performance on mobile (small CSS baseline)
- Progressive enhancement: functionality improves with capability
- Easier to reason about content flow

Pattern:
1. Start with base styles (mobile).
2. Add `@media (min-width: ...)` rules for increasingly larger viewports.
3. Optimize assets (images, fonts) for small screens, then load higher-quality assets on larger screens.

Example structure:

```css
/* base (mobile) */
.button { padding: 0.6rem 1rem; font-size: 1rem; }

/* tablet */
@media (min-width: 768px) {
  .button { padding: 0.8rem 1.25rem; font-size: 1.05rem; }
}

/* desktop */
@media (min-width: 1024px) {
  .button { padding: 1rem 1.5rem; font-size: 1.1rem; }
}
```

## 1.5 Building the Puppy Lover’s Page Using Media Query

We'll implement a simplified Puppy Lover's page layout that adapts from a single-column mobile layout to a two-column tablet layout and a three-column desktop layout. The project includes a header, hero, cards grid, and footer.

HTML (simplified):

```html
<div class="page">
  <header class="site-header">
    <div class="brand">Puppy Lovers</div>
    <nav class="main-nav">...links...</nav>
  </header>

  <main>
    <section class="hero">...hero content...</section>
    <section class="cards grid"> <!-- cards container -->
      <article class="card">...card content...</article>
      <!-- repeat cards -->
    </section>
  </main>

  <footer>...footer content...</footer>
</div>
```

CSS (mobile-first with media queries):

```css
/* Base styles - mobile first */
:root { --gap: 1rem; }
.page { font-family: system-ui, sans-serif; color: #222; }
.site-header { display: flex; justify-content: space-between; align-items: center; padding: 1rem; }
.hero { padding: 2rem 1rem; text-align: center; }
.grid { display: grid; gap: var(--gap); grid-template-columns: 1fr; }
.card { background: #fff; border-radius: 8px; padding: 1rem; box-shadow: 0 2px 6px rgba(0,0,0,0.06); }

/* Tablet */
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
  .hero { text-align: left; padding: 3rem; }
  .site-header { padding: 1.5rem 2rem; }
}

/* Desktop */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
  .page { max-width: 1200px; margin: 0 auto; }
  .hero { padding: 4rem 2rem; }
}
```

Accessibility and performance considerations:
- Use `loading="lazy"` for images in cards
- Ensure adequate color contrast for text over backgrounds
- Use `prefers-reduced-motion` media query to disable animations for users who prefer reduced motion

Demo note: There's a `Puppy-Lovers-Project` folder in `CSS/Part-II` for integrating styles into the live project.

## 1.6 Media Query – Demo Class Practice

Practice exercises and class activities to cement concepts.

Exercise 1 — Responsive Cards
- Create a cards grid that shows 1 column on mobile, 2 columns on tablet, and 3 columns on desktop. Use the mobile-first pattern.

Exercise 2 — Navigation Collapse
- Build a navigation that shows a hamburger menu on small screens and expanded horizontal nav on larger screens using media queries.

Exercise 3 — Theme Toggle Respecting prefers-color-scheme
- Implement dark mode styles using `@media (prefers-color-scheme: dark)` and a JS toggle that persists user preference.

Exercise 4 — Art Direction with the `picture` Element
- Use the `picture` element and media queries to serve different image crops for mobile, tablet, and desktop.

Exercise 5 — Puppy Lover’s Page Mini Project
- Integrate the page markup above and implement styles with media queries. Optimize images and ensure accessibility.

---

## Resources & Further Reading
- MDN: Using media queries — https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries
- A List Apart: Responsive Web Design — https://alistapart.com/article/responsive-web-design/
- Google Developers: Responsive Web Design Basics — https://web.dev/responsive-web-design-basics/

---

**[← Previous: Color](../11-Color/README.md)** | **[Next: Conclusion](../13-Conclusion/README.md)**

---

*Practice responsive design frequently — it’s the backbone of modern web development.*