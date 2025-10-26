# Bootstrap — Rapid Responsive UI with a Popular Framework

## Overview
Bootstrap is a widely used open-source CSS framework that provides prebuilt components, layout utilities, and a responsive grid system to help you rapidly build responsive, mobile-first interfaces. This README covers what Bootstrap is, how to use it, containers, breakpoints, the grid system (rows & columns), and a mobile-first demo to reinforce concepts.

## 1.1 What is Bootstrap

Bootstrap is a front-end toolkit originally developed by Twitter. It includes:
- A responsive grid system
- Pre-styled UI components (buttons, forms, cards, navbars, modals, etc.)
- Utility classes for spacing, alignment, display, and more
- JavaScript plugins (via vanilla JS or bundled with Popper for dropdowns/tooltips)

Bootstrap accelerates development by providing consistent, well-tested, accessible patterns out-of-the-box. The most popular stable releases are Bootstrap 4 and Bootstrap 5; Bootstrap 5 removed the jQuery dependency and modernized utilities.

## 1.2 How Do We Use Bootstrap

You can use Bootstrap via CDN or by downloading and compiling the source with your build process.

CDN usage (quick start):

```html
<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Optional JS and Popper for dropdowns/tooltips -->
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.6/dist/umd/popper.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.min.js"></script>
```

Using with NPM (build step):

```bash
npm install bootstrap
# then import in your SCSS or JS bundle
@import 'bootstrap/scss/bootstrap';
```

Customizing Bootstrap:
- Use Sass variables to change breakpoints, colors, and spacing
- Import only the components/utilities you need to reduce CSS size
- Leverage utility classes for quick layout work, and add custom CSS for brand styles

## 1.3 Bootstrap Containers

Containers center and horizontally pad your site's contents. Bootstrap provides three container types:
- `.container` — responsive fixed-width container
- `.container-fluid` — full width, spanning the entire viewport
- `.container-{breakpoint}` — container fixed width until a specific breakpoint (e.g., `.container-md`)

Example:

```html
<div class="container">
  <div class="row">
    <div class="col">Column</div>
  </div>
</div>

<div class="container-fluid">
  Full width content
</div>
```

## 1.4 Bootstrap Breakpoints

Bootstrap's breakpoints (Bootstrap 5 default):

- `xs` (extra small): <576px — no media query (mobile first base)
- `sm` (small): ≥576px
- `md` (medium): ≥768px
- `lg` (large): ≥992px
- `xl` (extra large): ≥1200px
- `xxl` (extra extra large): ≥1400px

Bootstrap's classes use these breakpoints for responsive utilities and grid behavior. Example utility: `d-sm-none d-md-block` hides an element on small screens and shows it on medium and up.

## 1.5 Bootstrap Grid System (Rows)

Rows are wrappers for columns and use negative margins to offset column padding (gutters). Always place columns inside `.row`.

Example:

```html
<div class="container">
  <div class="row">
    <div class="col">Column 1</div>
    <div class="col">Column 2</div>
  </div>
</div>
```

Row behaviors:
- Rows create horizontal groups of columns
- Use `.gx-*` and `.gy-*` classes to control gutter x/y spacing
- Use `.row-cols-*` to set equal-width columns across breakpoints

## 1.6 Bootstrap Grid System (Columns)

Columns define responsive widths using breakpoint-specific classes: `.col`, `.col-sm-6`, `.col-md-4`, etc. Columns stack vertically on smaller viewports unless otherwise specified.

Examples:

```html
<!-- Two equal columns on all screens -->
<div class="row">
  <div class="col">A</div>
  <div class="col">B</div>
</div>

<!-- Different widths across breakpoints -->
<div class="row">
  <div class="col-12 col-md-8">Main</div>
  <div class="col-6 col-md-4">Sidebar</div>
</div>

<!-- Auto-layout columns with variable content -->
<div class="row">
  <div class="col">Variable width</div>
  <div class="col-auto">Content width</div>
  <div class="col">Variable width</div>
</div>
```

Accessibility notes:
- Use semantic elements inside columns (e.g., `main`, `article`, `aside`) and ensure keyboard focus order is logical.

## 1.7 Bootstrap Demo – Part II (Mobile First)

We'll create a small responsive layout using Bootstrap's mobile-first utilities.

HTML example:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <title>Puppy Lovers — Bootstrap Demo</title>
  </head>
  <body>
    <header class="bg-light py-3">
      <div class="container d-flex justify-content-between align-items-center">
        <h1 class="h3 mb-0">Puppy Lovers</h1>
        <nav>
          <ul class="nav">
            <li class="nav-item"><a class="nav-link" href="#">Home</a></li>
            <li class="nav-item"><a class="nav-link" href="#">About</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Contact</a></li>
          </ul>
        </nav>
      </div>
    </header>

    <main class="container py-4">
      <section class="row">
        <div class="col-12 col-md-8">
          <div class="p-3 bg-white rounded shadow-sm">Main content (cards, articles, etc.)</div>
        </div>
        <aside class="col-6 col-md-4">
          <div class="p-3 bg-white rounded shadow-sm">Sidebar content</div>
        </aside>
      </section>

      <section class="row mt-4 row-cols-1 row-cols-sm-2 row-cols-md-3 g-3">
        <div class="col">
          <div class="card">
            <img src="/images/puppy1.jpg" class="card-img-top" alt="Puppy 1">
            <div class="card-body">
              <h5 class="card-title">Puppy 1</h5>
              <p class="card-text">Description</p>
            </div>
          </div>
        </div>
        <!-- repeat cards -->
      </section>
    </main>

    <footer class="bg-dark text-white py-3 mt-4">
      <div class="container">&copy; Puppy Lovers</div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.6/dist/umd/popper.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.min.js"></script>
  </body>
</html>
```

Hands-on exercises:
- Convert a static layout to Bootstrap using containers, rows, and columns
- Add responsive utilities to toggle element visibility at different breakpoints
- Customize Bootstrap variables via Sass and rebuild a lighter CSS bundle

---

## Resources
- Official Bootstrap docs: https://getbootstrap.com/
- Bootstrap customization with Sass: https://getbootstrap.com/docs/5.3/customize/sass/

---

**[← Previous: Media Query](../14-Media-Query/README.md)** | **[Next: Conclusion](../13-Conclusion/README.md)**

---

*Bootstrap speeds development with a consistent, responsive set of tools — great for prototypes and production.*