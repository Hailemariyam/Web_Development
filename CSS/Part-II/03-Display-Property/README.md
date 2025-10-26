# 2.3 Display Property - Layout Foundation

## 📋 **Learning Objectives**
By the end of this lesson, you will:
- Master all CSS display values and their behaviors
- Understand block vs inline vs inline-block elements
- Learn modern layout methods: Flexbox and Grid
- Understand how display affects document flow
- Apply display properties for responsive layouts

---

## 🎯 **What You'll Learn**

### **Display Fundamentals**
Understanding how display controls element layout behavior.

### **Layout Methods**
From basic block/inline to advanced Flexbox and Grid.

### **Responsive Applications**
Using display for mobile-first responsive design.

---

## 📦 **Display Value Types**

### **1. Block Display**
Elements take full width and start on new lines.

```css
/* Block elements (default for div, p, h1-h6, etc.) */
.block-example {
    display: block;

    /* Block characteristics */
    width: 100%;           /* Takes full width by default */
    height: auto;          /* Height based on content */
    margin: 20px 0;        /* Vertical margins work normally */
    padding: 15px;         /* All padding values work */

    /* Visual styling */
    background: #e3f2fd;
    border: 2px solid #1976d2;
    border-radius: 4px;
}

/* Block elements stack vertically */
.block-container .block-item {
    display: block;
    margin-bottom: 1rem;
    padding: 1rem;
    background: #f8f9fa;
    border-left: 4px solid #007cba;
}
```

```html
<!-- Block elements example -->
<div class="block-container">
    <div class="block-item">Block Element 1</div>
    <div class="block-item">Block Element 2</div>
    <div class="block-item">Block Element 3</div>
</div>
```

### **2. Inline Display**
Elements flow with text and only take necessary width.

```css
/* Inline elements (default for span, a, strong, etc.) */
.inline-example {
    display: inline;

    /* Inline characteristics */
    /* width and height are ignored */
    /* width: 200px;     ❌ Won't work */
    /* height: 100px;    ❌ Won't work */

    /* Only horizontal margins/padding work fully */
    margin: 0 10px;        /* ✅ Horizontal margins work */
    /* margin: 10px 0;    ❌ Vertical margins ignored */

    padding: 5px 10px;     /* ✅ Horizontal padding works */
    /* vertical padding doesn't affect line height properly */

    /* Visual styling */
    background: #fff3e0;
    border: 1px solid #f57c00;
    color: #e65100;
}

/* Inline elements in text flow */
.text-content {
    line-height: 1.6;
}

.text-content .highlight {
    display: inline;
    background: yellow;
    padding: 2px 4px;
    border-radius: 2px;
}
```

```html
<!-- Inline elements example -->
<p class="text-content">
    This is a paragraph with
    <span class="inline-example">inline elements</span>
    that flow naturally with the
    <span class="highlight">text content</span>
    and don't break the line flow.
</p>
```

### **3. Inline-Block Display**
Best of both worlds: flows inline but accepts block properties.

```css
/* Inline-block elements */
.inline-block-example {
    display: inline-block;

    /* Accepts width and height like block */
    width: 150px;
    height: 100px;

    /* Accepts all margins and padding */
    margin: 10px;
    padding: 15px;

    /* Flows horizontally like inline */
    vertical-align: top;    /* Control vertical alignment */

    /* Visual styling */
    background: #e8f5e8;
    border: 2px solid #4caf50;
    border-radius: 8px;
    text-align: center;
}

/* Navigation using inline-block */
.nav-inline-block {
    text-align: center;
    background: #2c3e50;
    padding: 1rem;
}

.nav-inline-block .nav-item {
    display: inline-block;
    margin: 0 0.5rem;
}

.nav-inline-block .nav-link {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    color: white;
    text-decoration: none;
    background: #34495e;
    border-radius: 4px;
    transition: background 0.3s;
}

.nav-inline-block .nav-link:hover {
    background: #4a6741;
}
```

### **4. None Display**
Completely removes element from document flow.

```css
/* Hidden elements */
.hidden {
    display: none;
    /* Element is completely removed from layout */
    /* No space is reserved for it */
}

/* Conditional display */
.mobile-only {
    display: none;
}

@media (max-width: 768px) {
    .mobile-only {
        display: block;
    }

    .desktop-only {
        display: none;
    }
}

/* Toggle visibility with JavaScript classes */
.modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.5);
    z-index: 1000;
}

.modal.active {
    display: flex;
    align-items: center;
    justify-content: center;
}
```

---

## 🔧 **Modern Layout: Flexbox**

### **Flex Container Properties**
```css
.flex-container {
    display: flex;

    /* Main axis direction */
    flex-direction: row;        /* row | row-reverse | column | column-reverse */

    /* Wrapping behavior */
    flex-wrap: nowrap;          /* nowrap | wrap | wrap-reverse */

    /* Shorthand for direction and wrap */
    flex-flow: row nowrap;

    /* Main axis alignment */
    justify-content: flex-start; /* flex-start | flex-end | center | space-between | space-around | space-evenly */

    /* Cross axis alignment */
    align-items: stretch;       /* stretch | flex-start | flex-end | center | baseline */

    /* Multi-line cross axis alignment */
    align-content: stretch;     /* stretch | flex-start | flex-end | center | space-between | space-around */

    /* Gap between items */
    gap: 1rem;                  /* Modern browsers */
}

/* Practical flexbox layouts */
.header-layout {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background: #2c3e50;
    color: white;
}

.card-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    padding: 2rem;
}

.card-grid .card {
    flex: 1 1 300px;           /* grow | shrink | basis */
    min-width: 0;              /* Prevent overflow */
}

.center-content {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

### **Flex Item Properties**
```css
.flex-item {
    /* Flexibility */
    flex-grow: 1;              /* How much to grow */
    flex-shrink: 1;            /* How much to shrink */
    flex-basis: auto;          /* Initial size before free space */

    /* Shorthand */
    flex: 1 1 auto;            /* grow shrink basis */
    flex: 1;                   /* Common shorthand for flex: 1 1 0 */

    /* Individual alignment */
    align-self: auto;          /* auto | flex-start | flex-end | center | baseline | stretch */

    /* Order */
    order: 0;                  /* Change visual order without changing HTML */
}

/* Practical flex item examples */
.sidebar {
    flex: 0 0 250px;           /* Fixed width sidebar */
}

.main-content {
    flex: 1;                   /* Take remaining space */
    min-width: 0;              /* Prevent overflow */
}

.footer-nav .nav-item {
    flex: 1;                   /* Equal width items */
    text-align: center;
}

.hero-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
```

---

## 🌐 **Modern Layout: CSS Grid**

### **Grid Container Properties**
```css
.grid-container {
    display: grid;

    /* Define columns and rows */
    grid-template-columns: 1fr 2fr 1fr;      /* Fractional units */
    grid-template-columns: 200px 1fr 200px;  /* Mixed units */
    grid-template-columns: repeat(3, 1fr);   /* Repeat function */
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); /* Responsive */

    grid-template-rows: auto 1fr auto;       /* Header, content, footer */

    /* Named grid areas */
    grid-template-areas:
        "header header header"
        "sidebar content content"
        "footer footer footer";

    /* Gap between grid items */
    gap: 2rem;                               /* row and column gap */
    row-gap: 1rem;                          /* Row gap only */
    column-gap: 2rem;                       /* Column gap only */

    /* Alignment */
    justify-items: stretch;                  /* Align items horizontally */
    align-items: stretch;                    /* Align items vertically */
    justify-content: center;                 /* Align grid horizontally */
    align-content: center;                   /* Align grid vertically */
}

/* Practical grid layouts */
.page-layout {
    display: grid;
    grid-template-areas:
        "header"
        "main"
        "footer";
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

@media (min-width: 768px) {
    .page-layout {
        grid-template-areas:
            "header header"
            "sidebar main"
            "footer footer";
        grid-template-columns: 250px 1fr;
    }
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

.dashboard-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 1rem;
}
```

### **Grid Item Properties**
```css
.grid-item {
    /* Position by line numbers */
    grid-column-start: 1;
    grid-column-end: 3;
    grid-row-start: 1;
    grid-row-end: 2;

    /* Shorthand */
    grid-column: 1 / 3;        /* Start / end */
    grid-row: 1 / 2;
    grid-area: 1 / 1 / 2 / 3;  /* row-start / col-start / row-end / col-end */

    /* Span syntax */
    grid-column: span 2;       /* Span 2 columns */
    grid-row: span 3;          /* Span 3 rows */

    /* Named areas */
    grid-area: header;         /* Use named grid area */

    /* Individual alignment */
    justify-self: center;      /* Horizontal alignment */
    align-self: center;        /* Vertical alignment */
}

/* Practical grid item examples */
.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main-content {
    grid-area: content;
}

.footer {
    grid-area: footer;
}

.featured-card {
    grid-column: span 2;       /* Take 2 columns */
    grid-row: span 2;          /* Take 2 rows */
}
```

---

## 📱 **Responsive Display Patterns**

### **Mobile-First Approach**
```css
/* Mobile first - start with mobile styles */
.responsive-layout {
    display: block;            /* Stack on mobile */
}

.responsive-layout .item {
    width: 100%;
    margin-bottom: 1rem;
}

/* Tablet styles */
@media (min-width: 768px) {
    .responsive-layout {
        display: flex;         /* Side by side on tablet */
        gap: 2rem;
    }

    .responsive-layout .item {
        flex: 1;
        margin-bottom: 0;
    }
}

/* Desktop styles */
@media (min-width: 1024px) {
    .responsive-layout {
        display: grid;         /* Grid on desktop */
        grid-template-columns: repeat(3, 1fr);
        gap: 3rem;
    }
}

/* Navigation patterns */
.nav {
    display: block;            /* Mobile: stacked navigation */
}

.nav .nav-item {
    display: block;
    width: 100%;
    border-bottom: 1px solid #eee;
}

@media (min-width: 768px) {
    .nav {
        display: flex;         /* Desktop: horizontal navigation */
        justify-content: space-between;
        align-items: center;
    }

    .nav .nav-item {
        display: inline-block;
        width: auto;
        border-bottom: none;
    }
}
```

### **Hide/Show Patterns**
```css
/* Utility classes for responsive display */
.show {
    display: block !important;
}

.hide {
    display: none !important;
}

/* Responsive utilities */
.mobile-only {
    display: block;
}

.tablet-only,
.desktop-only {
    display: none;
}

@media (min-width: 768px) {
    .mobile-only {
        display: none;
    }

    .tablet-only {
        display: block;
    }
}

@media (min-width: 1024px) {
    .tablet-only {
        display: none;
    }

    .desktop-only {
        display: block;
    }
}

/* Progressive enhancement */
.enhanced-layout {
    display: block;            /* Fallback */
    display: flex;             /* Modern browsers */
}

@supports (display: grid) {
    .enhanced-layout {
        display: grid;         /* If grid is supported */
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    }
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Card Layout System**
```html
<div class="card-system">
    <div class="card card--featured">
        <h3>Featured Card</h3>
        <p>This card spans 2 columns</p>
    </div>
    <div class="card">
        <h3>Regular Card</h3>
        <p>Standard card content</p>
    </div>
    <div class="card">
        <h3>Another Card</h3>
        <p>More content here</p>
    </div>
</div>
```

```css
.card-system {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

.card {
    display: flex;
    flex-direction: column;
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    overflow: hidden;
    transition: transform 0.3s;
}

.card:hover {
    transform: translateY(-4px);
}

.card--featured {
    grid-column: span 2;       /* Take 2 grid columns */
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
}

.card h3 {
    margin: 0;
    padding: 1.5rem 1.5rem 0.5rem;
    font-size: 1.25rem;
}

.card p {
    margin: 0;
    padding: 0 1.5rem 1.5rem;
    flex-grow: 1;
    line-height: 1.6;
}

/* Mobile adjustments */
@media (max-width: 768px) {
    .card-system {
        grid-template-columns: 1fr;    /* Single column on mobile */
    }

    .card--featured {
        grid-column: span 1;           /* No spanning on mobile */
    }
}
```

### **Example 2: Navigation Bar**
```html
<nav class="main-nav">
    <div class="nav-brand">
        <img src="logo.svg" alt="Logo">
    </div>

    <div class="nav-menu">
        <a href="#" class="nav-link">Home</a>
        <a href="#" class="nav-link">About</a>
        <a href="#" class="nav-link">Services</a>
        <a href="#" class="nav-link">Contact</a>
    </div>

    <div class="nav-actions">
        <button class="btn btn--primary">Get Started</button>
    </div>
</nav>
```

```css
.main-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background: white;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    position: sticky;
    top: 0;
    z-index: 100;
}

.nav-brand img {
    height: 40px;
}

.nav-menu {
    display: flex;
    align-items: center;
    gap: 2rem;
}

.nav-link {
    color: #2c3e50;
    text-decoration: none;
    font-weight: 500;
    padding: 0.5rem 1rem;
    border-radius: 4px;
    transition: all 0.3s;
}

.nav-link:hover {
    background: #f8f9fa;
    color: #007cba;
}

.nav-actions {
    display: flex;
    align-items: center;
}

/* Mobile responsive */
@media (max-width: 768px) {
    .main-nav {
        flex-direction: column;
        gap: 1rem;
    }

    .nav-menu {
        flex-direction: column;
        gap: 0.5rem;
        width: 100%;
    }

    .nav-link {
        display: block;
        text-align: center;
        width: 100%;
    }

    .nav-actions {
        width: 100%;
        justify-content: center;
    }
}
```

---

## 📝 **Summary**

### **Display Value Comparison:**

| Display | Block | Inline | Inline-Block | Flex | Grid |
|---------|-------|--------|--------------|------|------|
| **Width/Height** | ✅ | ❌ | ✅ | ✅ | ✅ |
| **Margins** | ✅ | Horizontal only | ✅ | ✅ | ✅ |
| **Line Breaking** | Always | Never | No | Configurable | Configurable |
| **Alignment** | Limited | Baseline | Vertical-align | Advanced | Advanced |
| **Use Case** | Layout blocks | Text elements | Buttons, icons | 1D layouts | 2D layouts |

### **Best Practices:**
1. **Choose the right display** - match the display to your layout needs
2. **Mobile-first responsive** - start with simple display, enhance for larger screens
3. **Use Flexbox for 1D layouts** - navigation bars, button groups, centering
4. **Use Grid for 2D layouts** - page layouts, card grids, dashboards
5. **Understand the cascade** - display affects how other properties work
6. **Test across devices** - ensure display changes work on all screen sizes

### **Next Steps:**
- Learn position property for advanced placement
- Master width and height for precise sizing
- Understand margin and padding for spacing

---

## 🔗 **Helpful Resources**

- [MDN Display Property](https://developer.mozilla.org/en-US/docs/Web/CSS/display) - Complete reference
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Complete flexbox guide
- [Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/) - Complete grid guide
- [Flexbox Froggy](https://flexboxfroggy.com/) - Interactive flexbox game
- [Grid Garden](https://cssgridgarden.com/) - Interactive grid game

---

**[← Previous: Common Properties](../02-Common-Properties/README.md)** | **[Next: Position Property →](../04-Position-Property/README.md)**

---

*Part of the CSS Properties & Styling series*