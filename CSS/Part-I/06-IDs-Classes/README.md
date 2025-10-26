# 1.6 IDs and Classes - Semantic Naming in CSS

## 📋 **Learning Objectives**
By the end of this lesson, you will:
- Understand the difference between IDs and classes
- Learn semantic naming conventions for maintainable CSS
- Master when to use IDs vs classes vs elements
- Understand specificity and its impact on CSS
- Learn best practices for naming and organizing selectors

---

## 🎯 **What You'll Learn**

### **IDs vs Classes**
Understanding the fundamental difference and appropriate usage of each.

### **Semantic Naming**
Creating meaningful names that describe purpose, not appearance.

### **CSS Specificity**
How the browser determines which styles to apply.

---

## 🆔 **Understanding IDs**

### **What are IDs?**
IDs are unique identifiers for HTML elements. Each ID should appear only once per page.

```html
<!-- HTML with IDs -->
<header id="main-header">
    <nav id="primary-navigation">
        <!-- Navigation content -->
    </nav>
</header>

<main id="main-content">
    <section id="hero-section">
        <!-- Hero content -->
    </section>
</main>

<footer id="main-footer">
    <!-- Footer content -->
</footer>
```

```css
/* CSS targeting IDs */
#main-header {
    background: #2c3e50;
    color: white;
    padding: 1rem 0;
}

#primary-navigation {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

#hero-section {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #007cba, #4ecdc4);
}
```

### **When to Use IDs:**
1. **Unique page landmarks** (header, footer, main content)
2. **JavaScript targeting** (specific functionality)
3. **Skip links** (accessibility navigation)
4. **Form labels** (label-input associations)
5. **Anchor links** (linking to specific page sections)

```html
<!-- Accessibility skip link -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<!-- Form label association -->
<label for="email-address">Email Address:</label>
<input type="email" id="email-address" name="email">

<!-- Section for anchor linking -->
<section id="about-us">
    <h2>About Us</h2>
    <!-- Content -->
</section>
```

---

## 🏷️ **Understanding Classes**

### **What are Classes?**
Classes are reusable identifiers that can be applied to multiple elements.

```html
<!-- HTML with classes -->
<div class="container">
    <div class="card featured-card">
        <h3 class="card-title">Featured Article</h3>
        <p class="card-description">This is a featured article description.</p>
        <button class="btn btn-primary">Read More</button>
    </div>

    <div class="card">
        <h3 class="card-title">Regular Article</h3>
        <p class="card-description">This is a regular article description.</p>
        <button class="btn btn-secondary">Read More</button>
    </div>
</div>
```

```css
/* CSS targeting classes */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
}

.card {
    background: white;
    border-radius: 8px;
    padding: 1.5rem;
    margin-bottom: 2rem;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.featured-card {
    border: 2px solid #007cba;
    background: linear-gradient(135deg, #f8f9fa, #e9ecef);
}

.card-title {
    font-size: 1.5rem;
    font-weight: 600;
    margin-bottom: 1rem;
    color: #2c3e50;
}

.card-description {
    color: #666;
    line-height: 1.6;
    margin-bottom: 1.5rem;
}
```

### **When to Use Classes:**
1. **Reusable components** (buttons, cards, navigation items)
2. **Styling variations** (different button styles, card types)
3. **Layout patterns** (grid systems, containers)
4. **State modifications** (active, disabled, hidden)
5. **Utility styles** (text alignment, margins, colors)

---

## 📝 **Semantic Naming Conventions**

### **BEM (Block Element Modifier)**
A popular naming methodology for maintainable CSS.

```html
<!-- BEM naming structure -->
<div class="card card--featured">
    <div class="card__header">
        <h3 class="card__title">Article Title</h3>
        <span class="card__date">Oct 25, 2025</span>
    </div>

    <div class="card__body">
        <p class="card__description">Article description goes here...</p>
    </div>

    <div class="card__footer">
        <button class="card__button card__button--primary">Read More</button>
    </div>
</div>
```

```css
/* BEM CSS structure */
/* Block */
.card {
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

/* Block modifier */
.card--featured {
    border: 2px solid #007cba;
    box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}

/* Elements */
.card__header {
    padding: 1.5rem 1.5rem 0;
    border-bottom: 1px solid #eee;
}

.card__title {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0 0 0.5rem;
    color: #2c3e50;
}

.card__date {
    font-size: 0.875rem;
    color: #666;
}

.card__body {
    padding: 1.5rem;
}

.card__description {
    color: #666;
    line-height: 1.6;
    margin: 0;
}

.card__footer {
    padding: 0 1.5rem 1.5rem;
}

.card__button {
    background: #007cba;
    color: white;
    border: none;
    padding: 0.75rem 1.5rem;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.875rem;
}

/* Element modifier */
.card__button--primary {
    background: #007cba;
}

.card__button--secondary {
    background: #6c757d;
}
```

### **Semantic vs Presentational Naming**

```css
/* ❌ Presentational naming (describes appearance) */
.red-text { color: red; }
.big-font { font-size: 24px; }
.left-box { float: left; }
.blue-button { background: blue; }

/* ✅ Semantic naming (describes purpose/meaning) */
.error-message { color: #e74c3c; }
.page-title { font-size: 2rem; }
.sidebar { /* layout properties */ }
.primary-action { background: #007cba; }

/* ✅ Even better - contextual semantic naming */
.form__error-message { color: #e74c3c; }
.article__title { font-size: 2rem; }
.layout__sidebar { /* layout properties */ }
.card__primary-button { background: #007cba; }
```

---

## ⚖️ **CSS Specificity**

### **Understanding Specificity**
Specificity determines which CSS rules are applied when multiple rules target the same element.

**Specificity Hierarchy (from highest to lowest):**
1. **Inline styles** (style="...")
2. **IDs** (#example)
3. **Classes, attributes, pseudo-classes** (.example, [type="text"], :hover)
4. **Elements and pseudo-elements** (div, p, ::before)

```css
/* Specificity examples */
/* Specificity: 0,0,0,1 (1 element) */
p {
    color: black;
}

/* Specificity: 0,0,1,0 (1 class) */
.highlight {
    color: blue;
}

/* Specificity: 0,1,0,0 (1 ID) */
#special {
    color: red;
}

/* Specificity: 0,0,1,1 (1 class + 1 element) */
p.highlight {
    color: green;
}

/* Specificity: 0,1,1,1 (1 ID + 1 class + 1 element) */
#special.highlight p {
    color: purple;
}
```

### **Calculating Specificity**
```css
/* Count each type of selector */

/* 0,0,0,1 - 1 element */
div { }

/* 0,0,1,0 - 1 class */
.container { }

/* 0,1,0,0 - 1 ID */
#header { }

/* 0,0,1,1 - 1 class + 1 element */
div.container { }

/* 0,0,2,0 - 2 classes */
.container.active { }

/* 0,1,1,1 - 1 ID + 1 class + 1 element */
#header .nav a { }

/* 0,0,1,2 - 1 class + 2 elements */
.nav ul li { }
```

---

## 🎯 **Best Practices for IDs and Classes**

### **1. Use Classes for Styling**
```css
/* ✅ Preferred - Use classes for styling */
.page-header {
    background: #2c3e50;
    padding: 1rem 0;
}

.main-navigation {
    display: flex;
    justify-content: space-between;
}

/* ❌ Avoid - IDs for styling (too specific) */
#page-header {
    background: #2c3e50;
    padding: 1rem 0;
}
```

### **2. Keep Specificity Low**
```css
/* ✅ Low specificity - easy to override */
.button {
    background: #007cba;
    color: white;
    padding: 0.75rem 1.5rem;
}

.button--large {
    padding: 1rem 2rem;
    font-size: 1.125rem;
}

/* ❌ High specificity - hard to override */
#main-content .sidebar .widget .button {
    background: #007cba;
}
```

### **3. Use Meaningful Names**
```css
/* ✅ Descriptive and meaningful */
.product-card { }
.user-profile { }
.error-message { }
.primary-navigation { }
.call-to-action { }

/* ❌ Vague or presentational */
.box { }
.thing { }
.red { }
.left { }
.big { }
```

### **4. Multiple Classes for Flexibility**
```html
<!-- ✅ Flexible class system -->
<button class="btn btn--primary btn--large">
    Large Primary Button
</button>

<button class="btn btn--secondary btn--small">
    Small Secondary Button
</button>

<div class="card card--featured card--shadow">
    Featured card with shadow
</div>
```

```css
/* Base styles */
.btn {
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 500;
    text-align: center;
    transition: all 0.2s;
}

/* Variations */
.btn--primary { background: #007cba; color: white; }
.btn--secondary { background: transparent; color: #007cba; border: 2px solid #007cba; }

/* Sizes */
.btn--small { padding: 0.5rem 1rem; font-size: 0.875rem; }
.btn--large { padding: 1rem 2rem; font-size: 1.125rem; }
```

---

## 🎨 **Practical Examples**

### **Example 1: Navigation Component**
```html
<nav class="navigation" id="main-navigation">
    <div class="navigation__container">
        <a href="#" class="navigation__logo">
            <img src="logo.svg" alt="Company Logo" class="navigation__logo-image">
        </a>

        <ul class="navigation__menu">
            <li class="navigation__item">
                <a href="#" class="navigation__link navigation__link--active">Home</a>
            </li>
            <li class="navigation__item">
                <a href="#" class="navigation__link">About</a>
            </li>
            <li class="navigation__item">
                <a href="#" class="navigation__link">Services</a>
            </li>
            <li class="navigation__item">
                <a href="#" class="navigation__link">Contact</a>
            </li>
        </ul>

        <button class="navigation__toggle" id="menu-toggle">
            <span class="navigation__toggle-line"></span>
            <span class="navigation__toggle-line"></span>
            <span class="navigation__toggle-line"></span>
        </button>
    </div>
</nav>
```

```css
.navigation {
    background: #2c3e50;
    position: sticky;
    top: 0;
    z-index: 100;
}

.navigation__container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 60px;
}

.navigation__logo {
    display: flex;
    align-items: center;
}

.navigation__logo-image {
    height: 40px;
    width: auto;
}

.navigation__menu {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
    gap: 2rem;
}

.navigation__item {
    /* Individual menu item */
}

.navigation__link {
    color: white;
    text-decoration: none;
    padding: 0.5rem 1rem;
    border-radius: 4px;
    transition: background 0.2s;
}

.navigation__link:hover {
    background: rgba(255,255,255,0.1);
}

.navigation__link--active {
    background: #34495e;
    font-weight: 600;
}

.navigation__toggle {
    display: none;
    background: transparent;
    border: none;
    flex-direction: column;
    gap: 4px;
    padding: 8px;
    cursor: pointer;
}

.navigation__toggle-line {
    width: 24px;
    height: 2px;
    background: white;
    transition: all 0.3s;
}

/* Mobile responsive */
@media (max-width: 768px) {
    .navigation__menu {
        display: none;
    }

    .navigation__toggle {
        display: flex;
    }
}
```

### **Example 2: Article Layout**
```html
<article class="article" id="main-article">
    <header class="article__header">
        <h1 class="article__title">Understanding CSS Specificity</h1>
        <div class="article__meta">
            <span class="article__author">John Doe</span>
            <time class="article__date" datetime="2025-10-25">October 25, 2025</time>
            <span class="article__reading-time">5 min read</span>
        </div>
    </header>

    <div class="article__content">
        <p class="article__intro">
            CSS specificity is a fundamental concept...
        </p>

        <h2 class="article__heading">What is Specificity?</h2>
        <p>Specificity determines which CSS rules...</p>

        <div class="article__highlight">
            <p>Important tip: Keep your CSS specificity as low as possible for better maintainability.</p>
        </div>
    </div>

    <footer class="article__footer">
        <div class="article__tags">
            <span class="tag tag--css">CSS</span>
            <span class="tag tag--web-development">Web Development</span>
        </div>

        <div class="article__share">
            <button class="btn btn--social btn--twitter">Share on Twitter</button>
            <button class="btn btn--social btn--facebook">Share on Facebook</button>
        </div>
    </footer>
</article>
```

---

## 🎯 **Practical Exercise**

### **Exercise: Build a Product Card Component**
Create a reusable product card using semantic naming:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Product Card Exercise</title>
    <style>
        /* Add your CSS here using semantic naming */
        /* Follow BEM methodology */
        /* Use classes for styling, IDs for unique elements only */
    </style>
</head>
<body>
    <div class="product-grid" id="featured-products">
        <div class="product-card product-card--featured">
            <div class="product-card__image-container">
                <img src="product1.jpg" alt="Product 1" class="product-card__image">
                <span class="product-card__badge product-card__badge--sale">Sale</span>
            </div>

            <div class="product-card__content">
                <h3 class="product-card__title">Amazing Product</h3>
                <p class="product-card__description">This product is amazing and you'll love it.</p>

                <div class="product-card__pricing">
                    <span class="product-card__price product-card__price--current">$29.99</span>
                    <span class="product-card__price product-card__price--original">$39.99</span>
                </div>

                <div class="product-card__actions">
                    <button class="btn btn--primary product-card__button">Add to Cart</button>
                    <button class="btn btn--secondary product-card__button">View Details</button>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```

---

## 📝 **Summary**

### **Key Differences:**

| Aspect | IDs | Classes |
|--------|-----|---------|
| **Uniqueness** | One per page | Multiple uses |
| **CSS Selector** | `#id-name` | `.class-name` |
| **Specificity** | High (100) | Medium (10) |
| **Best Use** | Page landmarks, JS targets | Styling, components |
| **Reusability** | Not reusable | Highly reusable |

### **Best Practices:**
1. **Use classes for styling** - more flexible and maintainable
2. **Use IDs for unique page elements** - navigation landmarks, form controls
3. **Keep specificity low** - easier to override and maintain
4. **Use semantic naming** - describe purpose, not appearance
5. **Follow naming conventions** - BEM, OOCSS, or consistent patterns
6. **Combine multiple classes** - flexible and modular approach

### **Next Steps:**
- Learn basic CSS selectors for targeting elements
- Understand advanced selectors and combinators
- Practice building component libraries with semantic naming

---

## 🔗 **Helpful Resources**

- [BEM Methodology](http://getbem.com/) - Naming convention guide
- [CSS Specificity Calculator](https://specificity.keegan.st/) - Calculate specificity
- [MDN CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) - Complete reference
- [CSS Guidelines](https://cssguidelin.es/) - Writing better CSS

---

**[← Previous: Container Thinking](../05-Container-Thinking/README.md)** | **[Next: Basic Selectors →](../07-Basic-Selectors/README.md)**

---

*Part of the CSS Fundamentals & Selectors series*