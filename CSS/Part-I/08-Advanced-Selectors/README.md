# 1.8 Advanced CSS Selectors

## 📋 **Learning Objectives**
By the end of this lesson, you will:
- Master advanced CSS selectors and combinators
- Understand child, sibling, and adjacent selectors
- Learn advanced pseudo-classes and pseudo-elements
- Use structural selectors for complex layouts
- Apply advanced attribute selectors effectively

---

## 🎯 **What You'll Learn**

### **Combinator Selectors**
Powerful selectors for targeting elements based on their relationships.

### **Advanced Pseudo-Classes**
Interactive and structural pseudo-classes for dynamic styling.

### **Pseudo-Elements**
Creating and styling virtual elements for enhanced design.

---

## 🔗 **Combinator Selectors**

### **1. Descendant Combinator (Space)**
Selects elements inside other elements (any level deep).

```css
/* All paragraphs inside articles */
article p {
    line-height: 1.8;
    margin-bottom: 1.5rem;
}

/* All links inside navigation */
nav a {
    color: white;
    text-decoration: none;
    padding: 0.5rem 1rem;
    display: block;
    transition: background 0.2s;
}

/* All images inside cards */
.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 4px;
}

/* Nested lists styling */
.sidebar ul li {
    padding: 0.5rem;
    border-bottom: 1px solid #eee;
}

.sidebar ul li:last-child {
    border-bottom: none;
}
```

### **2. Child Combinator (>)**
Selects direct children only (one level deep).

```css
/* Direct children only */
.nav > li {
    display: inline-block;
    margin-right: 1rem;
}

/* vs descendant selector */
.nav li {
    /* This would select ALL li elements inside .nav,
       including nested ones */
}

/* Header direct children */
.header > h1 {
    margin: 0;
    font-size: 2rem;
}

/* Card direct children */
.card > .title {
    font-size: 1.5rem;
    font-weight: 600;
    margin-bottom: 1rem;
}

/* Form direct inputs */
.form-group > input {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
}

/* Grid direct items */
.grid > .item {
    flex: 1;
    padding: 1rem;
    background: white;
    border-radius: 4px;
}
```

### **3. Adjacent Sibling Combinator (+)**
Selects the immediately following sibling element.

```css
/* Paragraph immediately after h2 */
h2 + p {
    font-size: 1.125rem;
    font-weight: 500;
    color: #2c3e50;
    margin-top: 0;
}

/* Button immediately after input */
input + button {
    margin-left: 0.5rem;
}

/* Label immediately after checkbox */
input[type="checkbox"] + label {
    margin-left: 0.5rem;
    cursor: pointer;
}

/* Article immediately after header */
.header + .article {
    margin-top: 2rem;
    padding-top: 2rem;
    border-top: 1px solid #eee;
}

/* Image immediately after title */
.title + img {
    margin-top: 1rem;
    border-radius: 8px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}
```

### **4. General Sibling Combinator (~)**
Selects all following sibling elements.

```css
/* All paragraphs after h2 */
h2 ~ p {
    margin-left: 1rem;
    padding-left: 1rem;
    border-left: 2px solid #007cba;
}

/* All sections after hero */
.hero ~ section {
    margin-top: 4rem;
}

/* All inputs after error */
.error ~ input {
    border-color: #e74c3c;
    background-color: #fdf2f2;
}

/* All list items after checked checkbox */
input:checked ~ .list-item {
    opacity: 0.6;
    text-decoration: line-through;
}
```

---

## 🎭 **Advanced Pseudo-Classes**

### **1. Structural Pseudo-Classes**

```css
/* First and last elements */
.menu-item:first-child {
    border-top-left-radius: 8px;
    border-top-right-radius: 8px;
}

.menu-item:last-child {
    border-bottom-left-radius: 8px;
    border-bottom-right-radius: 8px;
}

/* Only child */
.container:only-child {
    width: 100%;
    max-width: none;
}

/* First and last of type */
h2:first-of-type {
    margin-top: 0;
    font-size: 2.5rem;
    color: #2c3e50;
}

p:last-of-type {
    margin-bottom: 0;
}

/* Only of type */
img:only-of-type {
    display: block;
    margin: 2rem auto;
    max-width: 100%;
}
```

### **2. Nth Child Selectors**

```css
/* Even and odd rows */
.table-row:nth-child(even) {
    background-color: #f8f9fa;
}

.table-row:nth-child(odd) {
    background-color: white;
}

/* Every third item */
.grid-item:nth-child(3n) {
    margin-right: 0;
}

.grid-item:nth-child(3n+1) {
    clear: left;
}

/* Advanced nth patterns */
.card:nth-child(4n+1) {
    background: linear-gradient(135deg, #667eea, #764ba2);
}

.card:nth-child(4n+2) {
    background: linear-gradient(135deg, #f093fb, #f5576c);
}

.card:nth-child(4n+3) {
    background: linear-gradient(135deg, #4facfe, #00f2fe);
}

.card:nth-child(4n+4) {
    background: linear-gradient(135deg, #43e97b, #38f9d7);
}

/* Nth from end */
.item:nth-last-child(2) {
    border-bottom: 2px solid #007cba;
}

.item:nth-last-child(-n+3) {
    /* Last 3 items */
    font-weight: 600;
}
```

### **3. Negation Pseudo-Class (:not)**

```css
/* All buttons except disabled */
button:not(:disabled) {
    cursor: pointer;
    transition: all 0.2s;
}

button:not(:disabled):hover {
    transform: translateY(-1px);
}

/* All links except external */
a:not([target="_blank"]) {
    color: #007cba;
}

a:not([target="_blank"]):hover {
    text-decoration: underline;
}

/* All inputs except checkboxes and radios */
input:not([type="checkbox"]):not([type="radio"]) {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 4px;
}

/* All list items except first */
li:not(:first-child) {
    border-top: 1px solid #eee;
    padding-top: 0.5rem;
}

/* Complex not selectors */
.nav-item:not(.active):not(.disabled) {
    opacity: 0.8;
}

.nav-item:not(.active):not(.disabled):hover {
    opacity: 1;
    background: rgba(255,255,255,0.1);
}
```

---

## ✨ **Pseudo-Elements**

### **1. ::before and ::after**

```css
/* Add content before/after elements */
.quote::before {
    content: """;
    font-size: 3rem;
    color: #007cba;
    line-height: 0;
    margin-right: 0.5rem;
    vertical-align: -0.4rem;
}

.quote::after {
    content: """;
    font-size: 3rem;
    color: #007cba;
    line-height: 0;
    margin-left: 0.5rem;
    vertical-align: -0.4rem;
}

/* Icon before links */
.external-link::before {
    content: "🔗";
    margin-right: 0.5rem;
}

.email-link::before {
    content: "✉️";
    margin-right: 0.5rem;
}

.phone-link::before {
    content: "📞";
    margin-right: 0.5rem;
}

/* Decorative elements */
.section-title::after {
    content: "";
    display: block;
    width: 50px;
    height: 3px;
    background: linear-gradient(90deg, #007cba, #4ecdc4);
    margin: 1rem auto 0;
}

/* Overlays */
.card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg,
        rgba(0,124,186,0.1),
        rgba(78,205,196,0.1));
    border-radius: inherit;
    pointer-events: none;
}
```

### **2. ::first-line and ::first-letter**

```css
/* Style first line of paragraphs */
.article p::first-line {
    font-weight: 600;
    color: #2c3e50;
}

/* Drop cap effect */
.article p:first-of-type::first-letter {
    float: left;
    font-size: 4rem;
    line-height: 3rem;
    margin: 0.5rem 0.5rem 0 0;
    font-family: Georgia, serif;
    color: #007cba;
    font-weight: bold;
}

/* Chapter intro styling */
.chapter-intro::first-line {
    font-variant: small-caps;
    font-weight: 600;
    color: #2c3e50;
    font-size: 1.1em;
}
```

### **3. ::selection**

```css
/* Custom text selection colors */
::selection {
    background: #007cba;
    color: white;
}

::-moz-selection {
    background: #007cba;
    color: white;
}

/* Different selection for specific elements */
.code::selection {
    background: #2c3e50;
    color: #f39c12;
}

.highlight::selection {
    background: #f39c12;
    color: #2c3e50;
}
```

### **4. ::placeholder**

```css
/* Style input placeholders */
input::placeholder {
    color: #999;
    font-style: italic;
    opacity: 1;
}

textarea::placeholder {
    color: #666;
    font-family: inherit;
}

/* Focus placeholder changes */
input:focus::placeholder {
    color: #ccc;
    font-style: normal;
}
```

---

## 🎨 **Advanced Attribute Selectors**

### **1. Complex Attribute Matching**

```css
/* Multiple attributes */
input[type="text"][required] {
    border-left: 3px solid #e74c3c;
}

input[type="email"][required]:valid {
    border-left-color: #28a745;
}

/* Case-insensitive matching */
[href*="youtube" i] {
    color: #ff0000;
}

[href*="YOUTUBE" i] {
    /* Also matches due to 'i' flag */
    color: #ff0000;
}

/* Language attributes */
[lang="en"] {
    font-family: "Helvetica Neue", sans-serif;
}

[lang="ar"] {
    direction: rtl;
    text-align: right;
    font-family: "Noto Sans Arabic", sans-serif;
}

/* Data attributes */
[data-status="error"] {
    color: #e74c3c;
    border-color: #e74c3c;
}

[data-status="success"] {
    color: #28a745;
    border-color: #28a745;
}

[data-status="warning"] {
    color: #f39c12;
    border-color: #f39c12;
}

/* File type styling */
[href$=".pdf"]::after {
    content: " 📄";
}

[href$=".doc"]::after,
[href$=".docx"]::after {
    content: " 📝";
}

[href$=".xls"]::after,
[href$=".xlsx"]::after {
    content: " 📊";
}

[href$=".zip"]::after,
[href$=".rar"]::after {
    content: " 🗜️";
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Advanced Navigation**

```html
<nav class="main-nav">
    <ul class="nav-list">
        <li class="nav-item active">
            <a href="#" class="nav-link">Home</a>
        </li>
        <li class="nav-item">
            <a href="#" class="nav-link">About</a>
            <ul class="sub-nav">
                <li><a href="#" class="sub-link">Team</a></li>
                <li><a href="#" class="sub-link">History</a></li>
            </ul>
        </li>
        <li class="nav-item">
            <a href="#" class="nav-link">Services</a>
        </li>
        <li class="nav-item">
            <a href="mailto:contact@example.com" class="nav-link">Contact</a>
        </li>
    </ul>
</nav>
```

```css
/* Navigation base */
.main-nav {
    background: #2c3e50;
    position: relative;
}

.nav-list {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
}

/* Direct nav items only */
.nav-list > .nav-item {
    position: relative;
}

/* All nav links */
.nav-link {
    display: block;
    color: white;
    text-decoration: none;
    padding: 1rem 1.5rem;
    transition: all 0.3s;
}

/* Hover states */
.nav-link:hover,
.nav-link:focus {
    background: rgba(255,255,255,0.1);
    color: #3498db;
}

/* Active state */
.nav-item.active > .nav-link {
    background: #34495e;
    font-weight: 600;
}

/* Add icon before email links */
[href^="mailto:"]::before {
    content: "✉️ ";
    margin-right: 0.5rem;
}

/* Sub navigation */
.sub-nav {
    position: absolute;
    top: 100%;
    left: 0;
    background: #34495e;
    min-width: 200px;
    list-style: none;
    margin: 0;
    padding: 0;
    opacity: 0;
    visibility: hidden;
    transform: translateY(-10px);
    transition: all 0.3s;
    box-shadow: 0 4px 20px rgba(0,0,0,0.2);
}

/* Show sub nav on hover */
.nav-item:hover .sub-nav {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
}

/* Sub navigation links */
.sub-link {
    display: block;
    color: white;
    text-decoration: none;
    padding: 0.75rem 1.5rem;
    transition: background 0.3s;
    border-bottom: 1px solid rgba(255,255,255,0.1);
}

.sub-link:hover {
    background: rgba(255,255,255,0.1);
    padding-left: 2rem;
}

/* Last sub nav item */
.sub-nav li:last-child .sub-link {
    border-bottom: none;
}
```

### **Example 2: Advanced Form Styling**

```html
<form class="advanced-form">
    <div class="form-section">
        <h3>Personal Information</h3>

        <div class="form-row">
            <div class="form-group">
                <label for="first-name">First Name *</label>
                <input type="text" id="first-name" name="firstName" required>
            </div>

            <div class="form-group">
                <label for="last-name">Last Name *</label>
                <input type="text" id="last-name" name="lastName" required>
            </div>
        </div>

        <div class="form-group">
            <label for="email">Email Address *</label>
            <input type="email" id="email" name="email" required>
        </div>

        <div class="form-group">
            <fieldset>
                <legend>Preferred Contact Method</legend>
                <label class="radio-label">
                    <input type="radio" name="contact" value="email" checked>
                    Email
                </label>
                <label class="radio-label">
                    <input type="radio" name="contact" value="phone">
                    Phone
                </label>
                <label class="radio-label">
                    <input type="radio" name="contact" value="mail">
                    Mail
                </label>
            </fieldset>
        </div>
    </div>

    <div class="form-section">
        <h3>Additional Information</h3>

        <div class="form-group">
            <label for="comments">Comments</label>
            <textarea id="comments" name="comments" rows="4"></textarea>
        </div>

        <div class="form-group">
            <label class="checkbox-label">
                <input type="checkbox" name="newsletter" value="yes">
                Subscribe to newsletter
            </label>
        </div>
    </div>

    <div class="form-actions">
        <button type="submit" class="btn btn-primary">Submit Form</button>
        <button type="reset" class="btn btn-secondary">Reset</button>
    </div>
</form>
```

```css
/* Form sections */
.form-section {
    margin-bottom: 2rem;
    padding: 1.5rem;
    border: 1px solid #eee;
    border-radius: 8px;
}

.form-section:not(:last-child) {
    margin-bottom: 2rem;
}

/* Section headers */
.form-section > h3 {
    margin-top: 0;
    margin-bottom: 1.5rem;
    color: #2c3e50;
    border-bottom: 2px solid #007cba;
    padding-bottom: 0.5rem;
}

/* Form rows */
.form-row {
    display: flex;
    gap: 1rem;
    margin-bottom: 1rem;
}

.form-row > .form-group {
    flex: 1;
}

/* All inputs except checkboxes and radios */
input:not([type="checkbox"]):not([type="radio"]),
textarea {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    transition: all 0.3s;
}

/* Focus states */
input:not([type="checkbox"]):not([type="radio"]):focus,
textarea:focus {
    border-color: #007cba;
    box-shadow: 0 0 0 3px rgba(0,124,186,0.1);
    outline: none;
}

/* Required field styling */
[required] {
    border-left: 3px solid #e74c3c;
}

[required]:valid {
    border-left-color: #28a745;
}

[required]:valid + label::after {
    content: " ✓";
    color: #28a745;
    font-weight: bold;
}

/* Email input icon */
[type="email"] {
    background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23666"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.89 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>');
    background-position: right 10px center;
    background-repeat: no-repeat;
    background-size: 20px;
    padding-right: 45px;
}

/* Radio and checkbox styling */
.radio-label,
.checkbox-label {
    display: flex;
    align-items: center;
    margin-bottom: 0.5rem;
    cursor: pointer;
    font-weight: normal;
}

.radio-label input,
.checkbox-label input {
    margin-right: 0.5rem;
    width: auto;
}

/* Checked state styling */
input[type="radio"]:checked + label,
input[type="checkbox"]:checked + label {
    font-weight: 600;
    color: #007cba;
}

/* Fieldset styling */
fieldset {
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 1rem;
    margin: 0;
}

legend {
    padding: 0 0.5rem;
    font-weight: 600;
    color: #2c3e50;
}

/* Form actions */
.form-actions {
    display: flex;
    gap: 1rem;
    justify-content: flex-end;
    margin-top: 2rem;
    padding-top: 2rem;
    border-top: 1px solid #eee;
}

/* Button styling */
.btn {
    padding: 0.75rem 1.5rem;
    border: 2px solid transparent;
    border-radius: 4px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
}

.btn-primary {
    background: #007cba;
    color: white;
    border-color: #007cba;
}

.btn-primary:hover {
    background: #005a87;
    border-color: #005a87;
    transform: translateY(-1px);
}

.btn-secondary {
    background: transparent;
    color: #6c757d;
    border-color: #6c757d;
}

.btn-secondary:hover {
    background: #6c757d;
    color: white;
}

/* Focus states for buttons */
.btn:focus {
    outline: 2px solid #007cba;
    outline-offset: 2px;
}
```

---

## 🎯 **Practice Exercise**

### **Exercise: Advanced Article Layout**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Advanced Selectors Exercise</title>
    <style>
        /* Add your advanced CSS here */
    </style>
</head>
<body>
    <article class="advanced-article">
        <header class="article-header">
            <h1>Advanced CSS Selectors Guide</h1>
            <div class="article-meta">
                <span class="author" data-author="expert">Dr. CSS Expert</span>
                <time datetime="2025-10-25">October 25, 2025</time>
                <span class="reading-time" data-time="15">15 min read</span>
            </div>
        </header>

        <div class="article-content">
            <p class="intro">This comprehensive guide covers advanced CSS selectors...</p>

            <h2>Combinator Selectors</h2>
            <p>Combinators allow you to select elements based on their relationships...</p>

            <ul class="selector-examples">
                <li>Child combinator (>)</li>
                <li>Adjacent sibling (+)</li>
                <li>General sibling (~)</li>
                <li class="featured">Descendant combinator (space)</li>
            </ul>

            <h3>External Resources</h3>
            <ul class="resource-list">
                <li><a href="https://developer.mozilla.org" target="_blank">MDN Web Docs</a></li>
                <li><a href="mailto:help@css.org">Email Support</a></li>
                <li><a href="guide.pdf">Download PDF</a></li>
                <li><a href="tel:+1234567890">Call Support</a></li>
            </ul>

            <div class="code-example" data-language="css">
                <pre><code>/* Advanced selector example */
.nav > li + li {
    border-left: 1px solid #ccc;
}</code></pre>
            </div>

            <blockquote class="highlight-quote">
                <p>Advanced selectors give you precise control over styling.</p>
            </blockquote>
        </div>

        <aside class="article-sidebar">
            <div class="related-articles">
                <h4>Related Articles</h4>
                <ul>
                    <li><a href="#">CSS Basics</a></li>
                    <li><a href="#">Flexbox Guide</a></li>
                    <li><a href="#">Grid Layout</a></li>
                </ul>
            </div>
        </aside>
    </article>
</body>
</html>
```

**Challenge:** Use advanced selectors to:
1. Style the first paragraph differently
2. Add icons before external links
3. Style every other list item
4. Create hover effects for navigation
5. Use pseudo-elements for decorative elements

---

## 📝 **Summary**

### **Advanced Selector Types:**

| Selector | Syntax | Description |
|----------|--------|-------------|
| **Child** | `parent > child` | Direct children only |
| **Adjacent Sibling** | `element + sibling` | Immediately following sibling |
| **General Sibling** | `element ~ sibling` | All following siblings |
| **Nth Child** | `:nth-child(n)` | Positional selection |
| **Not** | `:not(selector)` | Negation |
| **Before/After** | `::before` `::after` | Virtual elements |

### **Best Practices:**
1. **Use combinators for relationships** - more semantic than classes
2. **Leverage pseudo-elements** - reduce HTML clutter
3. **Apply nth selectors for patterns** - zebra striping, grids
4. **Use :not() to exclude elements** - cleaner than multiple selectors
5. **Combine selectors strategically** - balance specificity and maintainability

### **Performance Considerations:**
- **Avoid universal selectors** in complex combinations
- **Right-to-left reading** - browsers read selectors from right to left
- **Be specific but not overly complex** - balance performance and maintainability

---

## 🔗 **Helpful Resources**

- [CSS Selectors Level 4](https://www.w3.org/TR/selectors-4/) - Latest specification
- [CSS Selectors Explained](https://css-tricks.com/almanac/) - CSS Tricks reference
- [Selector Performance](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Writing_efficient_CSS) - MDN performance guide
- [CSS Diner](https://flukeout.github.io/) - Interactive selector practice

---

**[← Previous: Basic Selectors](../07-Basic-Selectors/README.md)** | **[Next: CSS Properties Introduction →](../../Part-II/01-CSS-Properties-Intro/README.md)**

---

*Part of the CSS Fundamentals & Selectors series*