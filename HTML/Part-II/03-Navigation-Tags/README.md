# 2.3 Navigation & Anchor Tags

Master the art of creating user-friendly navigation systems and effective linking strategies using semantic HTML elements.

## 🎯 Learning Objectives

By the end of this section, you will:
- Create semantic navigation with the `<nav>` element
- Master anchor tags (`<a>`) for various linking scenarios
- Build navigation menus using list elements
- Implement accessible navigation patterns
- Understand internal vs external linking strategies

## 🧭 The `<nav>` Element

The `<nav>` element represents a section of navigation links:

```html
<nav aria-label="Main navigation">
  <!-- Navigation links go here -->
</nav>
```

### When to Use `<nav>`:
- ✅ Main site navigation
- ✅ Table of contents
- ✅ Breadcrumb navigation
- ✅ Pagination links
- ❌ Social media links in footer
- ❌ Single isolated link

## 🔗 Anchor Tags (`<a>`) Deep Dive

### Basic Link Syntax:
```html
<a href="destination">Link text</a>
```

### Link Types and Examples:

#### 1. External Links
```html
<a href="https://www.example.com" target="_blank" rel="noopener">
  Visit Example.com
</a>
```

#### 2. Internal Page Links
```html
<a href="about.html">About Us</a>
<a href="contact.html">Contact</a>
```

#### 3. Section Links (Same Page)
```html
<a href="#section1">Go to Section 1</a>
<a href="#top">Back to Top</a>

<!-- Target sections -->
<h2 id="section1">Section 1</h2>
<div id="top">Top of page</div>
```

#### 4. Email Links
```html
<a href="mailto:contact@example.com">Send Email</a>
<a href="mailto:contact@example.com?subject=Hello&body=Hi there!">
  Send Email with Subject
</a>
```

#### 5. Phone Links
```html
<a href="tel:+1234567890">Call Us: (123) 456-7890</a>
```

#### 6. Download Links
```html
<a href="document.pdf" download>Download PDF</a>
<a href="document.pdf" download="my-document.pdf">Download with Custom Name</a>
```

## 📋 List Elements for Navigation

### Unordered Lists (`<ul>`) for Menus
```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="services.html">Services</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

### Ordered Lists (`<ol>`) for Sequential Navigation
```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/products">Products</a></li>
    <li><a href="/products/laptops">Laptops</a></li>
    <li>MacBook Pro</li>
  </ol>
</nav>
```

## 🏗️ Navigation Patterns

### 1. Horizontal Navigation Bar
```html
<nav aria-label="Main navigation">
  <ul class="main-nav">
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/services">Services</a></li>
    <li><a href="/portfolio">Portfolio</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

### 2. Dropdown Menu Structure
```html
<nav aria-label="Main navigation">
  <ul class="main-nav">
    <li>
      <a href="/services">Services</a>
      <ul class="dropdown">
        <li><a href="/web-design">Web Design</a></li>
        <li><a href="/web-development">Web Development</a></li>
        <li><a href="/seo">SEO Services</a></li>
      </ul>
    </li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

### 3. Breadcrumb Navigation
```html
<nav aria-label="Breadcrumb">
  <ol class="breadcrumb">
    <li><a href="/">Home</a></li>
    <li><a href="/electronics">Electronics</a></li>
    <li><a href="/electronics/computers">Computers</a></li>
    <li>Laptops</li>
  </ol>
</nav>
```

### 4. Table of Contents
```html
<nav aria-label="Table of contents">
  <h2>Table of Contents</h2>
  <ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li>
      <a href="#advanced-topics">Advanced Topics</a>
      <ol>
        <li><a href="#performance">Performance</a></li>
        <li><a href="#security">Security</a></li>
      </ol>
    </li>
    <li><a href="#conclusion">Conclusion</a></li>
  </ol>
</nav>
```

## ♿ Accessibility Best Practices

### 1. Descriptive Link Text
```html
<!-- Good -->
<a href="report.pdf">Download the Annual Report (PDF, 2MB)</a>

<!-- Avoid -->
<a href="report.pdf">Click here</a>
```

### 2. ARIA Labels for Context
```html
<nav aria-label="Main navigation">
  <!-- Main site navigation -->
</nav>

<nav aria-label="Footer links">
  <!-- Footer navigation -->
</nav>
```

### 3. Current Page Indication
```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/" aria-current="page">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

### 4. Skip Links for Screen Readers
```html
<a href="#main-content" class="skip-link">Skip to main content</a>

<nav aria-label="Main navigation">
  <!-- navigation -->
</nav>

<main id="main-content">
  <!-- main content -->
</main>
```

## 🎯 Practical Projects

### Project 1: Multi-Level Navigation
Build a complete website navigation with:
- Main horizontal menu
- Dropdown submenus
- Breadcrumb navigation
- Footer links

### Project 2: Single Page Navigation
Create a long-form page with:
- Table of contents at the top
- Smooth scrolling to sections
- "Back to top" links
- Progress indicator

### Project 3: Mobile-Friendly Menu
Design navigation that works on all devices:
- Hamburger menu for mobile
- Touch-friendly link sizes
- Proper spacing and contrast

## 🛠️ Hands-On Exercises

### Exercise 1: Basic Navigation Menu
```html
<!-- Create a navigation menu for a restaurant website -->
<nav aria-label="Main navigation">
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="menu.html">Menu</a></li>
    <li><a href="about.html">About Us</a></li>
    <li><a href="reservations.html">Reservations</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

### Exercise 2: Content Navigation
```html
<!-- Create table of contents for a tutorial -->
<nav aria-label="Tutorial sections">
  <h2>What You'll Learn</h2>
  <ol>
    <li><a href="#setup">Setup Your Environment</a></li>
    <li><a href="#basics">HTML Basics</a></li>
    <li><a href="#styling">Adding CSS</a></li>
    <li><a href="#interactions">JavaScript Interactions</a></li>
    <li><a href="#deployment">Deploying Your Site</a></li>
  </ol>
</nav>
```

### Exercise 3: Footer Navigation
```html
<!-- Create comprehensive footer navigation -->
<footer>
  <nav aria-label="Footer navigation">
    <div class="footer-section">
      <h3>Company</h3>
      <ul>
        <li><a href="/about">About Us</a></li>
        <li><a href="/careers">Careers</a></li>
        <li><a href="/press">Press</a></li>
      </ul>
    </div>

    <div class="footer-section">
      <h3>Support</h3>
      <ul>
        <li><a href="/help">Help Center</a></li>
        <li><a href="/contact">Contact Us</a></li>
        <li><a href="/faq">FAQ</a></li>
      </ul>
    </div>

    <div class="footer-section">
      <h3>Legal</h3>
      <ul>
        <li><a href="/privacy">Privacy Policy</a></li>
        <li><a href="/terms">Terms of Service</a></li>
        <li><a href="/cookies">Cookie Policy</a></li>
      </ul>
    </div>
  </nav>
</footer>
```

## 💡 Pro Tips

### 1. Link States and Feedback
```html
<!-- Provide visual feedback for different link states -->
<style>
a:link { color: #0066cc; }
a:visited { color: #800080; }
a:hover { color: #0099ff; }
a:focus { outline: 2px solid #ff6600; }
a:active { color: #ff0000; }
</style>
```

### 2. External Link Indicators
```html
<!-- Indicate external links -->
<a href="https://external-site.com" target="_blank" rel="noopener">
  External Link
  <span aria-label="(opens in new tab)">↗</span>
</a>
```

### 3. Download Link Information
```html
<!-- Provide file type and size information -->
<a href="manual.pdf">
  User Manual
  <span class="file-info">(PDF, 2.3MB)</span>
</a>
```

## ✅ Best Practices Checklist

- [ ] Use semantic `<nav>` elements for navigation sections
- [ ] Write descriptive link text that makes sense out of context
- [ ] Include `aria-label` attributes for navigation context
- [ ] Indicate current page in navigation
- [ ] Use `rel="noopener"` for external links with `target="_blank"`
- [ ] Ensure all interactive elements are keyboard accessible
- [ ] Test navigation with screen readers
- [ ] Provide multiple ways to navigate (menu, search, sitemap)

## 🔗 Quick Navigation

- [← Previous: 2.2 Steps to Create HTML Pages](../02-HTML-Page-Creation/README.md)
- [← Back to Part II Overview](../README.md)
- [Next: 2.4 Semantic HTML Tags →](../04-Semantic-Tags/README.md)

## 📚 Additional Resources

- [MDN: Navigation Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/nav)
- [WebAIM: Navigation](https://webaim.org/techniques/navigation/)
- [W3C: Page Structure Navigation](https://www.w3.org/WAI/tutorials/page-structure/navigation/)

---

**Navigation mastered!** You can now create user-friendly, accessible navigation systems. Continue to [2.4 Semantic HTML Tags](../04-Semantic-Tags/README.md) to learn about page structure.

*Estimated completion time: 2 hours*