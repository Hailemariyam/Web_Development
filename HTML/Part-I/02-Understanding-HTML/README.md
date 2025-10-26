# 1.2 Understanding HTML

Now that you know what HTML is, let's dive deeper into how HTML actually works and understand its core structure and concepts.

## 🎯 Learning Objectives

By the end of this section, you will understand:
- HTML document structure and anatomy
- Elements, tags, and attributes
- HTML syntax rules and conventions
- Basic Document Object Model (DOM) concepts
- How browsers interpret HTML

## 🏗️ HTML Document Structure

Every HTML document follows a standard structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document Title</title>
</head>
<body>
    <h1>Welcome to My Page</h1>
    <p>This is a paragraph of text.</p>
</body>
</html>
```

### Document Components:

1. **`<!DOCTYPE html>`**: Tells the browser this is an HTML5 document
2. **`<html>`**: Root element that contains all other elements
3. **`<head>`**: Contains metadata (information about the document)
4. **`<body>`**: Contains the visible content of the page

## 🏷️ Elements, Tags, and Attributes

### HTML Elements
An **element** is a complete HTML component, consisting of:
- Opening tag
- Content (optional)
- Closing tag (if needed)

```html
<p>This is a paragraph element</p>
```

### HTML Tags
**Tags** are the markup that define elements:
- **Opening tag**: `<tagname>`
- **Closing tag**: `</tagname>`
- **Self-closing tag**: `<tagname />` (for elements without content)

#### Tag Examples:
```html
<!-- Container tags (have opening and closing) -->
<h1>Heading</h1>
<p>Paragraph</p>
<div>Division</div>

<!-- Self-closing tags (no content) -->
<img src="image.jpg" alt="Description">
<br>
<hr>
```

### HTML Attributes
**Attributes** provide additional information about elements:

```html
<img src="photo.jpg" alt="A beautiful sunset" width="300">
<a href="https://example.com" target="_blank">Visit Example</a>
<div id="header" class="navigation">Content</div>
```

**Common Attributes:**
- `id`: Unique identifier for an element
- `class`: CSS class name(s) for styling
- `src`: Source file path (for images, videos, etc.)
- `href`: Link destination (for anchor tags)
- `alt`: Alternative text (for images)
- `lang`: Language of the content

## 📝 HTML Syntax Rules

### 1. Tag Case Sensitivity
HTML is **not case-sensitive**, but **lowercase is recommended**:
```html
<!-- Recommended -->
<h1>Title</h1>

<!-- Works but not recommended -->
<H1>Title</H1>
<h1>Title</h1>
```

### 2. Proper Nesting
Elements must be properly nested (closed in reverse order of opening):
```html
<!-- Correct nesting -->
<div>
    <p>Text in <strong>bold</strong> format</p>
</div>

<!-- Incorrect nesting -->
<div>
    <p>Text in <strong>bold</p></strong>
</div>
```

### 3. Attribute Syntax
- Attribute values should be quoted
- Use lowercase attribute names
- No spaces around the equals sign

```html
<!-- Correct -->
<img src="image.jpg" alt="Description">

<!-- Avoid -->
<img src = image.jpg alt = Description>
```

### 4. Self-Closing Tags
Some elements don't need closing tags:
```html
<img src="photo.jpg" alt="Photo">
<br>
<hr>
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
```

## 🌳 Understanding the DOM (Document Object Model)

The **DOM** is how browsers represent your HTML document as a tree structure:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Page</title>
</head>
<body>
    <h1>Welcome</h1>
    <p>Hello <strong>world</strong>!</p>
</body>
</html>
```

**DOM Tree Visualization:**
```
html
├── head
│   └── title
│       └── "My Page"
└── body
    ├── h1
    │   └── "Welcome"
    └── p
        ├── "Hello "
        ├── strong
        │   └── "world"
        └── "!"
```

### DOM Concepts:
- **Parent**: Element that contains other elements
- **Child**: Element contained within another element
- **Sibling**: Elements at the same level
- **Ancestor**: Any parent, grandparent, etc.
- **Descendant**: Any child, grandchild, etc.

## 🔍 How Browsers Process HTML

### 1. Parsing
Browser reads HTML from top to bottom and builds the DOM tree

### 2. Rendering
Browser displays the content based on:
- HTML structure
- CSS styling (if present)
- Default browser styles

### 3. Error Handling
Browsers are forgiving and try to fix common errors:
- Missing closing tags
- Improperly nested elements
- Invalid attributes

**Example of browser error correction:**
```html
<!-- What you write -->
<p>Paragraph 1
<p>Paragraph 2</p>

<!-- How browser interprets it -->
<p>Paragraph 1</p>
<p>Paragraph 2</p>
```

## 📋 HTML Content Categories

HTML5 groups elements into categories:

### 1. **Metadata Content**
Information about the document:
- `<title>`, `<meta>`, `<link>`, `<style>`, `<script>`

### 2. **Flow Content**
Most elements that can appear in the body:
- `<p>`, `<div>`, `<h1>`, `<img>`, `<span>`, etc.

### 3. **Sectioning Content**
Defines document structure:
- `<article>`, `<section>`, `<nav>`, `<aside>`

### 4. **Heading Content**
Section headings:
- `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>`

### 5. **Phrasing Content**
Text and inline elements:
- `<span>`, `<strong>`, `<em>`, `<a>`, `<img>`

## 🎨 Block vs Inline Elements

### Block Elements
- Take up full width available
- Start on a new line
- Can contain other block and inline elements

```html
<div>Block element</div>
<p>Another block element</p>
<h1>Heading block element</h1>
```

**Common block elements:** `div`, `p`, `h1-h6`, `ul`, `ol`, `li`, `header`, `footer`, `section`

### Inline Elements
- Take up only necessary width
- Don't start on a new line
- Can only contain other inline elements

```html
<span>Inline</span> <strong>elements</strong> <em>flow</em> together.
```

**Common inline elements:** `span`, `a`, `strong`, `em`, `img`, `br`, `code`

## ✅ Best Practices

1. **Use lowercase** for tag and attribute names
2. **Quote attribute values** (even if not required)
3. **Properly nest elements** (close in reverse order)
4. **Use semantic elements** when possible
5. **Include alt text** for images
6. **Validate your HTML** regularly
7. **Indent code** for readability

## 🧪 Practice Exercise

Try to identify the parts of this HTML snippet:

```html
<article class="blog-post" id="post-1">
    <header>
        <h2>Understanding HTML</h2>
        <p>Published on <time datetime="2025-10-25">October 25, 2025</time></p>
    </header>
    <p>HTML is the foundation of <em>all</em> web pages.</p>
    <img src="html-diagram.png" alt="HTML structure diagram">
</article>
```

**Questions:**
1. How many elements are in this snippet?
2. Which elements are containers (have other elements inside)?
3. What attributes are used and what do they do?
4. Can you draw the DOM tree for this structure?

## 📝 Key Takeaways

- HTML documents have a **standard structure** (DOCTYPE, html, head, body)
- **Elements** are made of opening tags, content, and closing tags
- **Attributes** provide additional information about elements
- **Proper nesting** is essential for valid HTML
- The **DOM** represents HTML as a tree structure
- Browsers are **forgiving** but it's better to write correct HTML

## 🤔 Self-Check Questions

- [ ] Can I identify the main parts of an HTML document?
- [ ] Do I understand the difference between elements, tags, and attributes?
- [ ] Can I explain what proper nesting means?
- [ ] Do I know the difference between block and inline elements?

## 🔗 Quick Navigation

- [← Previous: 1.1 Introduction to HTML](../01-Introduction/README.md)
- [← Back to Part I Overview](../README.md)
- [Next: 1.3 Using VS Code for HTML →](../03-VS-Code-Setup/README.md)

## 📚 Additional Resources

- [MDN: HTML Element Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [W3Schools: HTML Elements](https://www.w3schools.com/html/html_elements.asp)
- [HTML5 Content Categories](https://developer.mozilla.org/en-US/docs/Web/HTML/Content_categories)

---

**Great progress!** You now understand HTML structure and syntax. Ready to set up your development environment? Continue to [1.3 Using VS Code for HTML](../03-VS-Code-Setup/README.md).

*Estimated completion time: 45 minutes*