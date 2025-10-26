# 1.4 Basic Rules of HTML Tags

Master the fundamental rules and syntax of HTML tags through hands-on practice and repetition.

## 🎯 Learning Objectives

By the end of this section, you will:
- Know the basic rules governing HTML tag usage
- Practice typing common HTML tags to build muscle memory
- Understand proper tag nesting and structure
- Recognize and fix common HTML syntax errors
- Apply consistent coding standards

## 📜 Fundamental HTML Tag Rules

### Rule 1: Tags Come in Pairs (Usually)
Most HTML elements have opening and closing tags:
```html
<h1>This is a heading</h1>
<p>This is a paragraph</p>
<strong>This text is bold</strong>
```

### Rule 2: Some Tags Are Self-Closing
Elements that don't contain content:
```html
<img src="photo.jpg" alt="A photo">
<br>
<hr>
<input type="text" name="username">
```

### Rule 3: Proper Nesting is Essential
Tags must be closed in reverse order of opening:
```html
<!-- Correct -->
<div>
  <p>Text with <strong>bold words</strong> here</p>
</div>

<!-- Incorrect -->
<div>
  <p>Text with <strong>bold words</p></strong>
</div>
```

### Rule 4: Use Lowercase
HTML is case-insensitive, but lowercase is the standard:
```html
<!-- Recommended -->
<h1>Title</h1>
<p>Paragraph</p>

<!-- Works but avoid -->
<H1>Title</H1>
<P>Paragraph</P>
```

### Rule 5: Quote Attribute Values
Always put attribute values in quotes:
```html
<!-- Correct -->
<img src="image.jpg" alt="Description" width="200">

<!-- Avoid -->
<img src=image.jpg alt=Description width=200>
```

## 🏷️ Common HTML Tags - Practice List

### Text Content Tags
Practice typing these repeatedly:
```html
<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<h3>Section Heading</h3>
<p>Paragraph text</p>
<strong>Bold text</strong>
<em>Italic text</em>
<span>Inline text</span>
```

### List Tags
```html
<ul>
  <li>Unordered list item</li>
  <li>Another item</li>
</ul>

<ol>
  <li>Ordered list item</li>
  <li>Second item</li>
</ol>
```

### Link and Media Tags
```html
<a href="https://example.com">Link text</a>
<img src="image.jpg" alt="Image description">
```

### Container Tags
```html
<div>Generic container</div>
<section>Content section</section>
<header>Page header</header>
<footer>Page footer</footer>
```

## ✋ Practice Exercises

### Exercise 1: Tag Typing Practice (10 minutes)
Type each of these 10 times without looking:
1. `<h1></h1>`
2. `<p></p>`
3. `<strong></strong>`
4. `<em></em>`
5. `<a href=""></a>`

### Exercise 2: Build These Structures
Create the following HTML structures:

**Task A: Simple Article**
```html
<article>
  <h2>Article Title</h2>
  <p>First paragraph of content.</p>
  <p>Second paragraph with <strong>bold text</strong>.</p>
</article>
```

**Task B: Navigation Menu**
```html
<nav>
  <ul>
    <li><a href="home.html">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

**Task C: Contact Information**
```html
<section>
  <h3>Contact Info</h3>
  <p>Email: <a href="mailto:email@example.com">email@example.com</a></p>
  <p>Phone: <strong>555-0123</strong></p>
</section>
```

### Exercise 3: Fix the Errors
Correct the HTML syntax errors in these examples:

**Problem 1:**
```html
<div>
  <h2>Title
  <p>Some text with <strong>bold content</p></strong>
</div>
```

**Problem 2:**
```html
<UL>
  <li>Item 1<li>
  <LI>Item 2</li>
</ul>
```

**Problem 3:**
```html
<img src=photo.jpg alt=My Photo>
<a href=https://example.com>Visit Site<a>
```

## 🎯 Tag Attributes Practice

### Common Attributes to Master
```html
<!-- ID attribute (unique identifier) -->
<div id="header">Header content</div>

<!-- Class attribute (for CSS styling) -->
<p class="highlight">Important text</p>

<!-- Multiple classes -->
<div class="container main-content">Content</div>

<!-- Link attributes -->
<a href="https://example.com" target="_blank" title="Visit Example">Link</a>

<!-- Image attributes -->
<img src="photo.jpg" alt="Description" width="300" height="200">

<!-- Form input attributes -->
<input type="email" name="email" required placeholder="Enter email">
```

### Practice: Add Attributes
Add appropriate attributes to these elements:
```html
<!-- Add id, class, and other relevant attributes -->
<div>Main container</div>
<img>
<a>External link</a>
<input>
```

## 🚫 Common Mistakes to Avoid

### 1. Forgetting Closing Tags
```html
<!-- Wrong -->
<p>Paragraph text
<div>Container content

<!-- Correct -->
<p>Paragraph text</p>
<div>Container content</div>
```

### 2. Improper Nesting
```html
<!-- Wrong -->
<p><div>This is invalid</div></p>

<!-- Correct -->
<div><p>This is valid</p></div>
```

### 3. Missing Quotes
```html
<!-- Wrong -->
<img src=image.jpg alt=My image>

<!-- Correct -->
<img src="image.jpg" alt="My image">
```

### 4. Inconsistent Case
```html
<!-- Avoid mixing cases -->
<DIV class="container">
  <P>Mixed case tags</p>
</div>

<!-- Use consistent lowercase -->
<div class="container">
  <p>Consistent lowercase</p>
</div>
```

## 📋 Daily Practice Routine

### Week 1: Foundation (Days 1-7)
- **Day 1-2**: Basic tags (h1-h6, p, strong, em)
- **Day 3-4**: Lists (ul, ol, li)
- **Day 5-6**: Links and images (a, img)
- **Day 7**: Review and combination practice

### Week 2: Structure (Days 8-14)
- **Day 8-9**: Container tags (div, section, header, footer)
- **Day 10-11**: Nested structures
- **Day 12-13**: Attributes practice
- **Day 14**: Complex document structures

## ✅ Self-Assessment Checklist

Before moving to the next section, ensure you can:
- [ ] Type common HTML tags quickly and accurately
- [ ] Properly nest HTML elements
- [ ] Add appropriate attributes to elements
- [ ] Identify and fix basic HTML syntax errors
- [ ] Create well-structured HTML without referring to examples

## 🎮 Gamify Your Practice

### Speed Challenges:
1. **Tag Race**: Type 20 different HTML tags in under 2 minutes
2. **Structure Build**: Create a complete page structure in 5 minutes
3. **Error Hunt**: Find and fix 10 HTML errors in 3 minutes

### Daily Goals:
- Type each common tag 10 times
- Build one new HTML structure
- Fix one broken HTML example

## 🔗 Quick Navigation

- [← Previous: 1.3 Using VS Code for HTML](../03-VS-Code-Setup/README.md)
- [← Back to Part I Overview](../README.md)
- [Next: 1.5 Build Your First HTML Page →](../05-First-HTML-Page/README.md)

## 📚 Additional Resources

- [HTML Tag Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [HTML Validator](https://validator.w3.org/)
- [Typing Practice Games](https://typing.com)

---

**Practice makes perfect!** Keep typing these tags until they become second nature. Ready to build your first page? Continue to [1.5 Build Your First HTML Page](../05-First-HTML-Page/README.md).

*Estimated completion time: 90 minutes*