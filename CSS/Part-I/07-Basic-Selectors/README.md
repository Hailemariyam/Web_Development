# 1.7 Basic CSS Selectors

## 📋 **Learning Objectives**
By the end of this lesson, you will:
- Master all basic CSS selectors (element, class, ID, universal)
- Understand selector combinations and grouping
- Learn attribute selectors and their practical uses
- Understand pseudo-classes for interactive styling
- Know when and how to use each selector type effectively

---

## 🎯 **What You'll Learn**

### **Fundamental Selectors**
The building blocks of CSS targeting and styling.

### **Selector Combinations**
How to combine selectors for precise targeting.

### **Practical Applications**
Real-world examples and best practices for each selector type.

---

## 🎯 **Basic Selector Types**

### **1. Universal Selector (*)**
Selects all elements on the page.

```css
/* Reset all margins and padding */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Apply base font to all elements */
* {
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
}
```

**Common Uses:**
- CSS resets and normalizations
- Applying box-sizing globally
- Debug styling (temporary borders)

```css
/* Debug helper - see all element boundaries */
* {
    border: 1px solid red !important;
}
```

### **2. Element Selectors (Type Selectors)**
Target elements by their HTML tag name.

```css
/* Style all paragraphs */
p {
    line-height: 1.6;
    margin-bottom: 1rem;
    color: #333;
}

/* Style all headings */
h1 {
    font-size: 2.5rem;
    font-weight: 700;
    margin-bottom: 1rem;
    color: #2c3e50;
}

h2 {
    font-size: 2rem;
    font-weight: 600;
    margin-bottom: 0.8rem;
    color: #34495e;
}

/* Style all links */
a {
    color: #007cba;
    text-decoration: none;
    transition: color 0.2s ease;
}

a:hover {
    color: #005a87;
    text-decoration: underline;
}

/* Style all images */
img {
    max-width: 100%;
    height: auto;
    display: block;
}

/* Style all lists */
ul, ol {
    margin-left: 1.5rem;
    margin-bottom: 1rem;
}

li {
    margin-bottom: 0.5rem;
}
```

### **3. Class Selectors (.class-name)**
Target elements with specific class attributes.

```css
/* Button component classes */
.btn {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
    font-weight: 500;
    text-align: center;
    text-decoration: none;
    border: 2px solid transparent;
    border-radius: 0.25rem;
    cursor: pointer;
    transition: all 0.2s ease;
}

.btn-primary {
    background: #007cba;
    color: white;
    border-color: #007cba;
}

.btn-secondary {
    background: transparent;
    color: #007cba;
    border-color: #007cba;
}

/* Layout classes */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
}

.row {
    display: flex;
    flex-wrap: wrap;
    margin: -0.5rem;
}

.col {
    flex: 1;
    padding: 0.5rem;
}

/* Utility classes */
.text-center {
    text-align: center;
}

.text-right {
    text-align: right;
}

.margin-bottom {
    margin-bottom: 1rem;
}

.hidden {
    display: none;
}
```

### **4. ID Selectors (#id-name)**
Target elements with specific ID attributes.

```css
/* Page structure IDs */
#header {
    background: #2c3e50;
    color: white;
    padding: 1rem 0;
    position: sticky;
    top: 0;
    z-index: 100;
}

#main-content {
    min-height: calc(100vh - 120px);
    padding: 2rem 0;
}

#footer {
    background: #34495e;
    color: white;
    text-align: center;
    padding: 2rem 0;
}

/* Specific component IDs */
#hero-section {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #007cba, #4ecdc4);
    color: white;
    text-align: center;
}

#contact-form {
    max-width: 600px;
    margin: 0 auto;
    padding: 2rem;
    background: white;
    border-radius: 8px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}
```

---

## 🔗 **Selector Combinations**

### **1. Multiple Selectors (Grouping)**
Apply the same styles to multiple elements.

```css
/* Group similar elements */
h1, h2, h3, h4, h5, h6 {
    font-family: Georgia, serif;
    font-weight: 600;
    line-height: 1.2;
    margin-bottom: 0.5rem;
    color: #2c3e50;
}

/* Group form elements */
input, textarea, select {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    font-family: inherit;
}

/* Group interactive elements */
button, .btn, input[type="submit"] {
    cursor: pointer;
    transition: all 0.2s ease;
}

/* Group text elements */
p, li, td, th {
    line-height: 1.6;
    color: #333;
}
```

### **2. Descendant Selectors (Space)**
Target elements inside other elements.

```css
/* Style links inside navigation */
nav a {
    color: white;
    text-decoration: none;
    padding: 0.5rem 1rem;
    display: block;
}

nav a:hover {
    background: rgba(255,255,255,0.1);
}

/* Style lists inside articles */
article ul {
    margin-left: 2rem;
    margin-bottom: 1.5rem;
}

article li {
    margin-bottom: 0.5rem;
    list-style-type: disc;
}

/* Style images inside cards */
.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 4px;
}

/* Style buttons inside forms */
form button {
    background: #007cba;
    color: white;
    border: none;
    padding: 0.75rem 2rem;
    border-radius: 4px;
    font-size: 1rem;
    margin-top: 1rem;
}
```

### **3. Class and Element Combinations**
Combine element and class selectors for specificity.

```css
/* Specific paragraph styling */
p.intro {
    font-size: 1.25rem;
    font-weight: 500;
    color: #2c3e50;
    margin-bottom: 2rem;
}

p.footnote {
    font-size: 0.875rem;
    color: #666;
    font-style: italic;
}

/* Specific link styling */
a.button {
    display: inline-block;
    background: #007cba;
    color: white;
    padding: 0.75rem 1.5rem;
    border-radius: 4px;
    text-decoration: none;
}

a.external {
    color: #e74c3c;
}

a.external::after {
    content: " ↗";
    font-size: 0.8em;
}

/* Specific list styling */
ul.horizontal {
    display: flex;
    list-style: none;
    gap: 1rem;
    margin: 0;
    padding: 0;
}

ol.steps {
    counter-reset: step-counter;
    list-style: none;
    padding-left: 0;
}

ol.steps li {
    counter-increment: step-counter;
    margin-bottom: 1rem;
    padding-left: 3rem;
    position: relative;
}

ol.steps li::before {
    content: counter(step-counter);
    position: absolute;
    left: 0;
    top: 0;
    background: #007cba;
    color: white;
    width: 2rem;
    height: 2rem;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 0.875rem;
}
```

---

## 🎨 **Attribute Selectors**

### **Basic Attribute Selectors**
Target elements based on their attributes.

```css
/* Target all elements with a specific attribute */
[data-tooltip] {
    position: relative;
    cursor: help;
    border-bottom: 1px dashed #666;
}

[required] {
    border-left: 3px solid #e74c3c;
}

[disabled] {
    opacity: 0.6;
    cursor: not-allowed;
}

/* Target elements with specific attribute values */
[type="email"] {
    background-image: url('email-icon.svg');
    background-position: right 10px center;
    background-repeat: no-repeat;
    background-size: 16px;
    padding-right: 40px;
}

[type="password"] {
    font-family: monospace;
    letter-spacing: 2px;
}

[target="_blank"] {
    color: #e74c3c;
}

[target="_blank"]::after {
    content: " ↗";
    font-size: 0.8em;
}
```

### **Advanced Attribute Selectors**
```css
/* Attribute contains value */
[class*="btn"] {
    cursor: pointer;
    transition: all 0.2s;
}

[href*="mailto:"] {
    color: #27ae60;
}

[href*="tel:"] {
    color: #3498db;
}

/* Attribute starts with value */
[class^="icon-"] {
    display: inline-block;
    width: 1em;
    height: 1em;
    margin-right: 0.5em;
}

[href^="http"] {
    color: #e74c3c;
}

[href^="http"]::after {
    content: " ↗";
}

/* Attribute ends with value */
[href$=".pdf"] {
    color: #c0392b;
}

[href$=".pdf"]::before {
    content: "📄 ";
}

[src$=".jpg"],
[src$=".jpeg"],
[src$=".png"],
[src$=".gif"] {
    border-radius: 4px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

---

## 🎭 **Pseudo-Class Selectors**

### **Link States**
```css
/* Link states in order: LVHA (LoVe HAte) */
a:link {
    color: #007cba;
    text-decoration: none;
}

a:visited {
    color: #6f42c1;
}

a:hover {
    color: #005a87;
    text-decoration: underline;
}

a:active {
    color: #004466;
}

/* Focus for accessibility */
a:focus {
    outline: 2px solid #007cba;
    outline-offset: 2px;
}
```

### **Form States**
```css
/* Input states */
input:focus {
    border-color: #007cba;
    box-shadow: 0 0 0 3px rgba(0, 124, 186, 0.1);
    outline: none;
}

input:valid {
    border-color: #28a745;
}

input:invalid {
    border-color: #dc3545;
}

input:disabled {
    background-color: #f8f9fa;
    color: #6c757d;
    cursor: not-allowed;
}

/* Checkbox and radio styling */
input[type="checkbox"]:checked + label {
    font-weight: 600;
    color: #007cba;
}

input[type="radio"]:checked + label::before {
    content: "✓ ";
    color: #28a745;
    font-weight: bold;
}
```

### **Structural Pseudo-Classes**
```css
/* First and last elements */
li:first-child {
    margin-top: 0;
}

li:last-child {
    margin-bottom: 0;
}

p:first-of-type {
    font-size: 1.25rem;
    font-weight: 500;
}

/* Nth child selectors */
tr:nth-child(even) {
    background-color: #f8f9fa;
}

tr:nth-child(odd) {
    background-color: white;
}

.grid-item:nth-child(3n) {
    margin-right: 0;
}

/* Target specific positions */
.card:nth-child(1) {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
}

.card:nth-child(2) {
    background: linear-gradient(135deg, #f093fb, #f5576c);
    color: white;
}

.card:nth-child(3) {
    background: linear-gradient(135deg, #4facfe, #00f2fe);
    color: white;
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Navigation Menu**
```html
<nav class="main-nav" id="primary-navigation">
    <ul class="nav-list">
        <li class="nav-item">
            <a href="#" class="nav-link active">Home</a>
        </li>
        <li class="nav-item">
            <a href="#" class="nav-link">About</a>
        </li>
        <li class="nav-item">
            <a href="mailto:contact@example.com" class="nav-link">Contact</a>
        </li>
        <li class="nav-item">
            <a href="http://blog.example.com" class="nav-link" target="_blank">Blog</a>
        </li>
    </ul>
</nav>
```

```css
/* Navigation container */
.main-nav {
    background: #2c3e50;
    padding: 0 1rem;
}

/* Navigation list */
.nav-list {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
    max-width: 1200px;
    margin: 0 auto;
}

/* Navigation items */
.nav-item {
    margin-right: 2rem;
}

.nav-item:last-child {
    margin-right: 0;
}

/* Navigation links */
.nav-link {
    display: block;
    color: white;
    text-decoration: none;
    padding: 1rem 0;
    transition: color 0.2s;
    border-bottom: 3px solid transparent;
}

.nav-link:hover,
.nav-link:focus {
    color: #3498db;
    border-bottom-color: #3498db;
}

.nav-link.active {
    color: #e74c3c;
    border-bottom-color: #e74c3c;
    font-weight: 600;
}

/* Email links */
[href^="mailto:"] {
    color: #27ae60 !important;
}

/* External links */
[target="_blank"]::after {
    content: " ↗";
    font-size: 0.8em;
    margin-left: 0.25em;
}
```

### **Example 2: Form Styling**
```html
<form class="contact-form" id="contact-form">
    <div class="form-group">
        <label for="name">Name *</label>
        <input type="text" id="name" name="name" required>
    </div>

    <div class="form-group">
        <label for="email">Email *</label>
        <input type="email" id="email" name="email" required>
    </div>

    <div class="form-group">
        <label for="phone">Phone</label>
        <input type="tel" id="phone" name="phone">
    </div>

    <div class="form-group">
        <label for="message">Message *</label>
        <textarea id="message" name="message" rows="5" required></textarea>
    </div>

    <button type="submit" class="btn btn-primary">Send Message</button>
</form>
```

```css
/* Form container */
.contact-form {
    max-width: 600px;
    margin: 0 auto;
    padding: 2rem;
    background: white;
    border-radius: 8px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

/* Form groups */
.form-group {
    margin-bottom: 1.5rem;
}

/* Labels */
label {
    display: block;
    font-weight: 600;
    margin-bottom: 0.5rem;
    color: #2c3e50;
}

/* All input types */
input, textarea {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    font-family: inherit;
    transition: border-color 0.2s, box-shadow 0.2s;
}

/* Focus states */
input:focus, textarea:focus {
    border-color: #007cba;
    box-shadow: 0 0 0 3px rgba(0, 124, 186, 0.1);
    outline: none;
}

/* Required fields */
[required] {
    border-left: 3px solid #e74c3c;
}

[required]:valid {
    border-left-color: #28a745;
}

/* Specific input types */
[type="email"] {
    background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23666"><path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.89 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>');
    background-position: right 10px center;
    background-repeat: no-repeat;
    background-size: 16px;
    padding-right: 40px;
}

[type="tel"] {
    background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23666"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>');
    background-position: right 10px center;
    background-repeat: no-repeat;
    background-size: 16px;
    padding-right: 40px;
}

/* Button styling */
button[type="submit"] {
    background: #007cba;
    color: white;
    border: none;
    padding: 1rem 2rem;
    border-radius: 4px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
    width: 100%;
}

button[type="submit"]:hover {
    background: #005a87;
}

button[type="submit"]:focus {
    outline: 2px solid #007cba;
    outline-offset: 2px;
}
```

---

## 🎯 **Practice Exercise**

### **Exercise: Style a Blog Post**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Basic Selectors Exercise</title>
    <style>
        /* Add your CSS here using various selector types */
    </style>
</head>
<body>
    <article class="blog-post" id="main-article">
        <header class="post-header">
            <h1 class="post-title">Understanding CSS Selectors</h1>
            <div class="post-meta">
                <span class="author">By John Doe</span>
                <time class="date" datetime="2025-10-25">October 25, 2025</time>
                <span class="reading-time">5 min read</span>
            </div>
        </header>

        <div class="post-content">
            <p class="intro">CSS selectors are the foundation of styling web pages...</p>

            <h2>Types of Selectors</h2>
            <ul class="selector-list">
                <li>Element selectors</li>
                <li>Class selectors</li>
                <li>ID selectors</li>
                <li>Attribute selectors</li>
            </ul>

            <h3>External Resources</h3>
            <p>Check out these helpful links:</p>
            <ul>
                <li><a href="https://developer.mozilla.org/docs/Web/CSS/CSS_Selectors" target="_blank">MDN CSS Selectors</a></li>
                <li><a href="mailto:help@example.com">Email for help</a></li>
                <li><a href="resources.pdf">Download PDF guide</a></li>
            </ul>

            <div class="highlight-box" data-tooltip="Important information">
                <p>Remember: Start with basic selectors before moving to advanced ones!</p>
            </div>
        </div>

        <footer class="post-footer">
            <div class="tags">
                <span class="tag">CSS</span>
                <span class="tag">Web Development</span>
                <span class="tag">Frontend</span>
            </div>
        </footer>
    </article>
</body>
</html>
```

**Challenge:** Style this blog post using:
1. Element selectors for basic typography
2. Class selectors for components
3. ID selectors for unique elements
4. Attribute selectors for links and special elements
5. Pseudo-classes for interactive states

---

## 📝 **Summary**

### **Selector Priority (Specificity):**
1. **Universal selector (*)**: 0 specificity
2. **Element selectors**: 1 specificity
3. **Class selectors**: 10 specificity
4. **ID selectors**: 100 specificity
5. **Inline styles**: 1000 specificity

### **Best Practices:**
1. **Use classes for styling** - most flexible and maintainable
2. **Use element selectors for base styles** - typography, reset
3. **Use IDs sparingly** - only for unique page landmarks
4. **Combine selectors purposefully** - increase specificity when needed
5. **Use attribute selectors for functionality** - form states, link types
6. **Apply pseudo-classes for interactions** - hover, focus, active states

### **Next Steps:**
- Learn advanced selectors and combinators
- Understand the CSS cascade and inheritance
- Practice building component libraries with proper selector usage

---

## 🔗 **Helpful Resources**

- [MDN CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) - Complete reference
- [CSS Selector Reference](https://www.w3schools.com/cssref/css_selectors.asp) - Quick lookup
- [CSS Diner](https://flukeout.github.io/) - Interactive selector game
- [Specificity Calculator](https://specificity.keegan.st/) - Calculate selector specificity

---

**[← Previous: IDs and Classes](../06-IDs-Classes/README.md)** | **[Next: Advanced Selectors →](../08-Advanced-Selectors/README.md)**

---

*Part of the CSS Fundamentals & Selectors series*