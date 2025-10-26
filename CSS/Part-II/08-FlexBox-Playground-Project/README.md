# 🎪 FlexBox Playground - CSS Flexbox Mastery

## 📋 **Project Overview**
The FlexBox Playground is an interactive learning environment designed to help developers master CSS Flexbox through hands-on experimentation and real-world examples. This project combines theoretical knowledge with practical application, featuring a comprehensive collection of Flexbox patterns, interactive demos, and progressive exercises that build from basic concepts to advanced layout techniques.

### **Project Goals**
- **Master Flexbox Fundamentals** - Understanding the core concepts and properties
- **Interactive Learning** - Hands-on experimentation with real-time visual feedback
- **Real-World Applications** - Practical layouts and common design patterns
- **Progressive Complexity** - Building from simple to advanced techniques
- **Reference Resource** - Comprehensive guide for future development
- **Cross-Browser Compatibility** - Ensuring consistent behavior across browsers

---

## 🎯 **Learning Objectives**

By completing this project, you will:
- **Understand Flexbox Model** - Master the flex container and flex item concepts
- **Control Layout Direction** - Use flex-direction for row and column layouts
- **Manage Space Distribution** - Apply justify-content and align-items effectively
- **Handle Wrapping** - Implement responsive layouts with flex-wrap
- **Control Item Behavior** - Use flex-grow, flex-shrink, and flex-basis
- **Create Responsive Designs** - Build layouts that adapt to different screen sizes
- **Solve Common Problems** - Address typical layout challenges with Flexbox
- **Optimize Performance** - Understand when and how to use Flexbox efficiently

---

## 🏗️ **Project Structure**

### **1. File Organization**

```
flexbox-playground/
├── index.html
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── base.css
│   ├── flexbox-demos.css
│   ├── interactive-examples.css
│   ├── patterns.css
│   └── playground.css
├── js/
│   ├── flexbox-controls.js
│   ├── interactive-demos.js
│   └── playground.js
├── examples/
│   ├── basic-layouts.html
│   ├── navigation-patterns.html
│   ├── card-layouts.html
│   ├── responsive-grids.html
│   └── advanced-patterns.html
├── assets/
│   ├── icons/
│   ├── images/
│   └── data/
└── docs/
    ├── flexbox-guide.md
    └── browser-support.md
```

### **2. Component Architecture**

```css
/* CSS Architecture for Flexbox Playground */
.playground {
    display: flex;
    min-height: 100vh;
    font-family: var(--font-family-mono);
}

.playground-sidebar {
    width: 320px;
    background: var(--color-gray-900);
    color: var(--color-gray-100);
    overflow-y: auto;
}

.playground-main {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.playground-header {
    background: white;
    border-bottom: 2px solid var(--color-gray-200);
    padding: var(--space-4);
}

.playground-content {
    flex: 1;
    display: flex;
    background: var(--color-gray-50);
}

.demo-area {
    flex: 1;
    padding: var(--space-6);
    background: white;
    margin: var(--space-4);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
}

.controls-panel {
    width: 300px;
    background: var(--color-gray-100);
    padding: var(--space-4);
    border-left: 2px solid var(--color-gray-200);
    overflow-y: auto;
}
```

---

## 🔧 **Flexbox Fundamentals**

### **1. Core Concepts**

```css
/* Flexbox Container (Parent) */
.flex-container {
    display: flex; /* or inline-flex */

    /* Main axis direction */
    flex-direction: row; /* row, row-reverse, column, column-reverse */

    /* Wrapping behavior */
    flex-wrap: nowrap; /* nowrap, wrap, wrap-reverse */

    /* Shorthand for direction and wrap */
    flex-flow: row nowrap;

    /* Main axis alignment */
    justify-content: flex-start; /* flex-start, flex-end, center, space-between, space-around, space-evenly */

    /* Cross axis alignment */
    align-items: stretch; /* stretch, flex-start, flex-end, center, baseline */

    /* Multi-line cross axis alignment */
    align-content: stretch; /* stretch, flex-start, flex-end, center, space-between, space-around, space-evenly */

    /* Gap between items (modern browsers) */
    gap: var(--space-4);
    row-gap: var(--space-4);
    column-gap: var(--space-4);
}

/* Flexbox Items (Children) */
.flex-item {
    /* Growth factor */
    flex-grow: 0; /* default: 0 */

    /* Shrink factor */
    flex-shrink: 1; /* default: 1 */

    /* Base size before growing/shrinking */
    flex-basis: auto; /* auto, content, or specific size */

    /* Shorthand for grow, shrink, basis */
    flex: 0 1 auto; /* default values */
    flex: 1; /* common: 1 1 0% */
    flex: auto; /* 1 1 auto */
    flex: none; /* 0 0 auto */

    /* Individual cross axis alignment */
    align-self: auto; /* auto, flex-start, flex-end, center, baseline, stretch */

    /* Order (visual order, doesn't affect tab order) */
    order: 0; /* default: 0, can be negative */
}
```

### **2. Visual Learning Examples**

```css
/* Example 1: Basic Flex Container */
.example-basic {
    display: flex;
    background: var(--color-primary-50);
    padding: var(--space-4);
    border-radius: var(--radius-lg);
    margin-bottom: var(--space-6);
}

.example-basic .item {
    background: var(--color-primary-500);
    color: white;
    padding: var(--space-4);
    margin: var(--space-1);
    border-radius: var(--radius-md);
    min-width: 60px;
    text-align: center;
    font-weight: var(--font-weight-semibold);
}

/* Example 2: Direction Control */
.direction-demo {
    display: flex;
    height: 300px;
    background: var(--color-secondary-50);
    padding: var(--space-4);
    border-radius: var(--radius-lg);
    margin-bottom: var(--space-6);
}

.direction-demo.row {
    flex-direction: row;
}

.direction-demo.column {
    flex-direction: column;
}

.direction-demo.row-reverse {
    flex-direction: row-reverse;
}

.direction-demo.column-reverse {
    flex-direction: column-reverse;
}

/* Example 3: Justify Content Visualization */
.justify-demo {
    display: flex;
    background: var(--color-accent-green-50);
    padding: var(--space-4);
    border-radius: var(--radius-lg);
    margin-bottom: var(--space-4);
    min-height: 100px;
    align-items: center;
}

.justify-demo.flex-start { justify-content: flex-start; }
.justify-demo.flex-end { justify-content: flex-end; }
.justify-demo.center { justify-content: center; }
.justify-demo.space-between { justify-content: space-between; }
.justify-demo.space-around { justify-content: space-around; }
.justify-demo.space-evenly { justify-content: space-evenly; }

/* Example 4: Align Items Visualization */
.align-demo {
    display: flex;
    background: var(--color-accent-purple-50);
    padding: var(--space-4);
    border-radius: var(--radius-lg);
    margin-bottom: var(--space-4);
    height: 200px;
}

.align-demo.flex-start { align-items: flex-start; }
.align-demo.flex-end { align-items: flex-end; }
.align-demo.center { align-items: center; }
.align-demo.baseline { align-items: baseline; }
.align-demo.stretch { align-items: stretch; }

.align-demo .item {
    background: var(--color-accent-purple-500);
    color: white;
    padding: var(--space-3);
    margin: var(--space-1);
    border-radius: var(--radius-md);
    min-width: 60px;
    text-align: center;
}

.align-demo .item:nth-child(2) {
    font-size: var(--font-size-lg);
    padding: var(--space-4);
}

.align-demo .item:nth-child(3) {
    font-size: var(--font-size-sm);
    padding: var(--space-2);
}
```

---

## 🎮 **Interactive Controls**

### **1. Control Panel Interface**

```css
/* Control Panel Styling */
.control-group {
    margin-bottom: var(--space-6);
    padding: var(--space-4);
    background: white;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
}

.control-label {
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-semibold);
    color: var(--color-gray-700);
    margin-bottom: var(--space-2);
    display: block;
}

.control-description {
    font-size: var(--font-size-xs);
    color: var(--color-gray-500);
    margin-bottom: var(--space-3);
    line-height: var(--line-height-relaxed);
}

/* Button Group Controls */
.button-group {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-1);
}

.control-btn {
    padding: var(--space-2) var(--space-3);
    background: var(--color-gray-100);
    border: 1px solid var(--color-gray-300);
    border-radius: var(--radius-md);
    font-size: var(--font-size-xs);
    font-weight: var(--font-weight-medium);
    color: var(--color-gray-700);
    cursor: pointer;
    transition: all var(--transition-fast);
    white-space: nowrap;
}

.control-btn:hover {
    background: var(--color-gray-200);
    border-color: var(--color-gray-400);
}

.control-btn.active {
    background: var(--color-primary-500);
    border-color: var(--color-primary-500);
    color: white;
}

/* Range Controls */
.range-control {
    width: 100%;
    margin: var(--space-2) 0;
}

.range-input {
    width: 100%;
    height: 6px;
    border-radius: var(--radius-full);
    background: var(--color-gray-200);
    outline: none;
    appearance: none;
}

.range-input::-webkit-slider-thumb {
    appearance: none;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--color-primary-500);
    cursor: pointer;
    border: 2px solid white;
    box-shadow: var(--shadow-sm);
}

.range-input::-moz-range-thumb {
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--color-primary-500);
    cursor: pointer;
    border: 2px solid white;
    box-shadow: var(--shadow-sm);
}

.range-value {
    display: inline-block;
    min-width: 40px;
    text-align: center;
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-medium);
    color: var(--color-primary-600);
    background: var(--color-primary-50);
    padding: var(--space-1) var(--space-2);
    border-radius: var(--radius-md);
    margin-left: var(--space-2);
}

/* Number Input */
.number-input {
    width: 80px;
    padding: var(--space-2);
    border: 1px solid var(--color-gray-300);
    border-radius: var(--radius-md);
    font-size: var(--font-size-sm);
    text-align: center;
}

.number-input:focus {
    outline: none;
    border-color: var(--color-primary-500);
    box-shadow: 0 0 0 3px var(--color-primary-100);
}
```

### **2. Interactive Flexbox Demo**

```css
/* Demo Container with Live Updates */
.live-demo-container {
    border: 3px dashed var(--color-gray-300);
    border-radius: var(--radius-lg);
    padding: var(--space-6);
    margin: var(--space-4) 0;
    background: var(--color-gray-50);
    position: relative;
    min-height: 200px;
    transition: all var(--transition-normal);
}

.live-demo-container::before {
    content: 'FLEX CONTAINER';
    position: absolute;
    top: -12px;
    left: var(--space-4);
    background: var(--color-gray-50);
    padding: 0 var(--space-2);
    font-size: var(--font-size-xs);
    font-weight: var(--font-weight-bold);
    color: var(--color-gray-500);
    letter-spacing: 0.05em;
}

.demo-flex-container {
    display: flex;
    min-height: 150px;
    background: rgba(59, 130, 246, 0.1);
    border-radius: var(--radius-md);
    padding: var(--space-2);
    position: relative;
    transition: all var(--transition-normal);
}

.demo-flex-item {
    background: var(--color-primary-500);
    color: white;
    border-radius: var(--radius-md);
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: var(--font-weight-semibold);
    font-size: var(--font-size-sm);
    min-width: 60px;
    min-height: 60px;
    margin: var(--space-1);
    border: 2px solid var(--color-primary-600);
    transition: all var(--transition-normal);
    position: relative;
    cursor: pointer;
}

.demo-flex-item:hover {
    transform: scale(1.05);
    box-shadow: var(--shadow-lg);
}

.demo-flex-item:nth-child(1) { background: var(--color-primary-500); }
.demo-flex-item:nth-child(2) { background: var(--color-secondary-500); }
.demo-flex-item:nth-child(3) { background: var(--color-accent-green); }
.demo-flex-item:nth-child(4) { background: var(--color-accent-purple); }
.demo-flex-item:nth-child(5) { background: var(--color-accent-red); }

/* Item-specific controls */
.demo-flex-item.selected {
    outline: 3px solid var(--color-yellow-400);
    outline-offset: 2px;
}

.demo-flex-item::after {
    content: attr(data-flex);
    position: absolute;
    bottom: -20px;
    left: 50%;
    transform: translateX(-50%);
    font-size: var(--font-size-xs);
    background: var(--color-gray-900);
    color: white;
    padding: var(--space-1) var(--space-2);
    border-radius: var(--radius-sm);
    white-space: nowrap;
    opacity: 0;
    transition: opacity var(--transition-fast);
}

.demo-flex-item:hover::after {
    opacity: 1;
}
```

---

## 🏗️ **Common Flexbox Patterns**

### **1. Navigation Patterns**

```css
/* Horizontal Navigation */
.nav-horizontal {
    display: flex;
    align-items: center;
    gap: var(--space-4);
    padding: var(--space-4) var(--space-6);
    background: white;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
    margin-bottom: var(--space-6);
}

.nav-brand {
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-bold);
    color: var(--color-primary-600);
    text-decoration: none;
}

.nav-menu {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
    gap: var(--space-4);
    flex: 1;
    justify-content: center;
}

.nav-link {
    color: var(--color-gray-700);
    text-decoration: none;
    padding: var(--space-2) var(--space-3);
    border-radius: var(--radius-md);
    transition: all var(--transition-fast);
}

.nav-link:hover {
    background: var(--color-gray-100);
    color: var(--color-primary-600);
}

.nav-actions {
    display: flex;
    gap: var(--space-2);
}

/* Vertical Navigation */
.nav-vertical {
    display: flex;
    flex-direction: column;
    width: 250px;
    background: var(--color-gray-900);
    color: white;
    min-height: 100vh;
    padding: var(--space-6);
}

.nav-vertical .nav-brand {
    color: white;
    margin-bottom: var(--space-8);
    padding-bottom: var(--space-4);
    border-bottom: 1px solid var(--color-gray-700);
}

.nav-vertical .nav-menu {
    flex-direction: column;
    gap: var(--space-2);
}

.nav-vertical .nav-link {
    color: var(--color-gray-300);
    padding: var(--space-3) var(--space-4);
    border-radius: var(--radius-md);
}

.nav-vertical .nav-link:hover {
    background: var(--color-gray-800);
    color: white;
}

/* Responsive Navigation */
.nav-responsive {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: var(--space-4);
    background: white;
    box-shadow: var(--shadow-sm);
}

.nav-toggle {
    display: none;
    flex-direction: column;
    gap: var(--space-1);
    background: none;
    border: none;
    cursor: pointer;
    padding: var(--space-2);
}

.nav-toggle-line {
    width: 24px;
    height: 2px;
    background: var(--color-gray-700);
    border-radius: var(--radius-full);
    transition: all var(--transition-fast);
}

@media (max-width: 767px) {
    .nav-responsive .nav-menu {
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background: white;
        flex-direction: column;
        padding: var(--space-4);
        box-shadow: var(--shadow-lg);
        transform: translateY(-100%);
        opacity: 0;
        visibility: hidden;
        transition: all var(--transition-normal);
    }

    .nav-responsive .nav-menu.open {
        transform: translateY(0);
        opacity: 1;
        visibility: visible;
    }

    .nav-toggle {
        display: flex;
    }
}
```

### **2. Card Layout Patterns**

```css
/* Equal Height Cards */
.card-container {
    display: flex;
    gap: var(--space-6);
    margin-bottom: var(--space-8);
}

.card-equal-height {
    flex: 1;
    display: flex;
    flex-direction: column;
    background: white;
    border-radius: var(--radius-lg);
    overflow: hidden;
    box-shadow: var(--shadow-md);
    transition: transform var(--transition-normal);
}

.card-equal-height:hover {
    transform: translateY(-4px);
}

.card-image {
    height: 200px;
    background: var(--color-gray-200);
    background-size: cover;
    background-position: center;
}

.card-content {
    padding: var(--space-6);
    flex: 1;
    display: flex;
    flex-direction: column;
}

.card-title {
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-semibold);
    margin-bottom: var(--space-2);
    color: var(--color-gray-900);
}

.card-description {
    color: var(--color-gray-600);
    line-height: var(--line-height-relaxed);
    flex: 1;
    margin-bottom: var(--space-4);
}

.card-footer {
    margin-top: auto;
}

/* Responsive Card Grid */
.card-grid {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-6);
    margin-bottom: var(--space-8);
}

.card-grid-item {
    flex: 1 1 300px;
    min-width: 300px;
    max-width: 400px;
}

/* Masonry-style Cards */
.card-masonry {
    display: flex;
    flex-direction: column;
    flex-wrap: wrap;
    max-height: 800px;
    gap: var(--space-4);
    overflow: hidden;
}

.card-masonry-item {
    width: calc(33.333% - var(--space-3));
    background: white;
    border-radius: var(--radius-lg);
    padding: var(--space-4);
    box-shadow: var(--shadow-sm);
    break-inside: avoid;
}

@media (max-width: 1023px) {
    .card-masonry-item {
        width: calc(50% - var(--space-2));
    }
}

@media (max-width: 767px) {
    .card-masonry {
        flex-direction: column;
        max-height: none;
    }

    .card-masonry-item {
        width: 100%;
    }
}
```

### **3. Form Layouts**

```css
/* Flexible Form Layout */
.form-flex {
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
    max-width: 500px;
    margin: 0 auto;
    padding: var(--space-6);
    background: white;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
}

.form-group-horizontal {
    flex-direction: row;
    align-items: center;
    gap: var(--space-4);
}

.form-group-horizontal label {
    flex: 0 0 120px;
    font-weight: var(--font-weight-medium);
}

.form-group-horizontal input,
.form-group-horizontal select {
    flex: 1;
}

.form-row {
    display: flex;
    gap: var(--space-4);
}

.form-row .form-group {
    flex: 1;
}

.form-actions {
    display: flex;
    justify-content: flex-end;
    gap: var(--space-3);
    margin-top: var(--space-4);
    padding-top: var(--space-4);
    border-top: 1px solid var(--color-gray-200);
}

/* Responsive Form */
@media (max-width: 767px) {
    .form-group-horizontal {
        flex-direction: column;
        align-items: stretch;
    }

    .form-group-horizontal label {
        flex: none;
    }

    .form-row {
        flex-direction: column;
    }

    .form-actions {
        flex-direction: column-reverse;
    }
}
```

### **4. Media Object Pattern**

```css
/* Media Object with Flexbox */
.media-object {
    display: flex;
    gap: var(--space-4);
    padding: var(--space-4);
    background: white;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
    margin-bottom: var(--space-4);
}

.media-figure {
    flex-shrink: 0;
}

.media-figure img {
    width: 60px;
    height: 60px;
    border-radius: 50%;
    object-fit: cover;
}

.media-content {
    flex: 1;
    min-width: 0; /* Important for text truncation */
}

.media-title {
    font-weight: var(--font-weight-semibold);
    margin-bottom: var(--space-1);
    color: var(--color-gray-900);
}

.media-description {
    color: var(--color-gray-600);
    line-height: var(--line-height-relaxed);
}

.media-meta {
    font-size: var(--font-size-sm);
    color: var(--color-gray-500);
    margin-top: var(--space-2);
}

/* Reverse Media Object */
.media-object-reverse {
    flex-direction: row-reverse;
}

/* Stacked Media Object */
.media-object-stacked {
    flex-direction: column;
    text-align: center;
}

.media-object-stacked .media-figure {
    align-self: center;
}
```

---

## 🎯 **Advanced Flexbox Techniques**

### **1. Flexible Sidebar Layout**

```css
/* Holy Grail Layout with Flexbox */
.holy-grail {
    display: flex;
    min-height: 100vh;
    flex-direction: column;
}

.holy-grail-header {
    flex-shrink: 0;
    background: var(--color-primary-600);
    color: white;
    padding: var(--space-4);
}

.holy-grail-body {
    display: flex;
    flex: 1;
}

.holy-grail-sidebar {
    flex: 0 0 250px;
    background: var(--color-gray-100);
    padding: var(--space-4);
    order: -1; /* Sidebar first in source, but can be reordered */
}

.holy-grail-main {
    flex: 1;
    padding: var(--space-6);
    background: white;
}

.holy-grail-aside {
    flex: 0 0 200px;
    background: var(--color-gray-50);
    padding: var(--space-4);
}

.holy-grail-footer {
    flex-shrink: 0;
    background: var(--color-gray-900);
    color: white;
    padding: var(--space-4);
}

/* Responsive Holy Grail */
@media (max-width: 1023px) {
    .holy-grail-body {
        flex-direction: column;
    }

    .holy-grail-sidebar,
    .holy-grail-aside {
        flex: none;
        order: 0;
    }
}
```

### **2. Sticky Footer with Flexbox**

```css
/* Sticky Footer Layout */
.page-container {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.page-header {
    flex-shrink: 0;
    background: var(--color-primary-600);
    color: white;
    padding: var(--space-4);
}

.page-main {
    flex: 1;
    padding: var(--space-6);
    background: var(--color-gray-50);
}

.page-footer {
    flex-shrink: 0;
    background: var(--color-gray-900);
    color: white;
    padding: var(--space-6);
    margin-top: auto; /* Push to bottom */
}
```

### **3. Flexible Grid System**

```css
/* Flexible Grid with Flexbox */
.flex-grid {
    display: flex;
    flex-wrap: wrap;
    margin: calc(var(--space-3) * -1);
}

.flex-grid-item {
    padding: var(--space-3);
    box-sizing: border-box;
}

/* Grid Sizes */
.flex-grid-1 { flex: 0 0 8.333333%; }
.flex-grid-2 { flex: 0 0 16.666667%; }
.flex-grid-3 { flex: 0 0 25%; }
.flex-grid-4 { flex: 0 0 33.333333%; }
.flex-grid-5 { flex: 0 0 41.666667%; }
.flex-grid-6 { flex: 0 0 50%; }
.flex-grid-7 { flex: 0 0 58.333333%; }
.flex-grid-8 { flex: 0 0 66.666667%; }
.flex-grid-9 { flex: 0 0 75%; }
.flex-grid-10 { flex: 0 0 83.333333%; }
.flex-grid-11 { flex: 0 0 91.666667%; }
.flex-grid-12 { flex: 0 0 100%; }

/* Auto-sizing */
.flex-grid-auto {
    flex: 1;
}

/* Responsive Grid */
@media (max-width: 767px) {
    .flex-grid-item {
        flex: 0 0 100% !important;
    }
}

@media (min-width: 768px) and (max-width: 1023px) {
    .flex-grid-item[class*="flex-grid-"]:not(.flex-grid-12) {
        flex: 0 0 50%;
    }
}
```

---

## 🔧 **Interactive Playground Features**

### **1. Live Code Editor**

```css
/* Code Editor Interface */
.code-editor {
    display: flex;
    flex-direction: column;
    height: 400px;
    border: 2px solid var(--color-gray-200);
    border-radius: var(--radius-lg);
    overflow: hidden;
    background: var(--color-gray-900);
    color: var(--color-gray-100);
    font-family: var(--font-family-mono);
}

.code-editor-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: var(--space-3) var(--space-4);
    background: var(--color-gray-800);
    border-bottom: 1px solid var(--color-gray-700);
}

.code-editor-title {
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-medium);
    color: var(--color-gray-300);
}

.code-editor-actions {
    display: flex;
    gap: var(--space-2);
}

.code-editor-btn {
    padding: var(--space-1) var(--space-2);
    background: var(--color-primary-600);
    color: white;
    border: none;
    border-radius: var(--radius-sm);
    font-size: var(--font-size-xs);
    cursor: pointer;
    transition: background var(--transition-fast);
}

.code-editor-btn:hover {
    background: var(--color-primary-700);
}

.code-editor-content {
    flex: 1;
    padding: var(--space-4);
    overflow: auto;
    background: var(--color-gray-900);
    white-space: pre-wrap;
    font-size: var(--font-size-sm);
    line-height: var(--line-height-relaxed);
    resize: none;
    border: none;
    outline: none;
    color: var(--color-gray-100);
}

/* Syntax Highlighting */
.syntax-property { color: #ff6b6b; }
.syntax-value { color: #4ecdc4; }
.syntax-selector { color: #ffe66d; }
.syntax-comment { color: #95a5a6; font-style: italic; }
.syntax-bracket { color: #f8f8f2; }
.syntax-important { color: #fd79a8; }
```

### **2. Results Preview**

```css
/* Preview Panel */
.preview-panel {
    display: flex;
    flex-direction: column;
    height: 400px;
    border: 2px solid var(--color-gray-200);
    border-radius: var(--radius-lg);
    overflow: hidden;
    background: white;
}

.preview-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: var(--space-3) var(--space-4);
    background: var(--color-gray-50);
    border-bottom: 1px solid var(--color-gray-200);
}

.preview-title {
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-medium);
    color: var(--color-gray-700);
}

.preview-controls {
    display: flex;
    gap: var(--space-2);
}

.device-preview {
    padding: var(--space-1) var(--space-2);
    background: var(--color-gray-200);
    border: none;
    border-radius: var(--radius-sm);
    font-size: var(--font-size-xs);
    cursor: pointer;
    transition: all var(--transition-fast);
}

.device-preview:hover,
.device-preview.active {
    background: var(--color-primary-600);
    color: white;
}

.preview-content {
    flex: 1;
    padding: var(--space-4);
    overflow: auto;
    background: white;
    transition: max-width var(--transition-normal);
}

/* Device Previews */
.preview-content.mobile {
    max-width: 375px;
    margin: 0 auto;
}

.preview-content.tablet {
    max-width: 768px;
    margin: 0 auto;
}

.preview-content.desktop {
    max-width: 100%;
}
```

---

## 🎯 **Project Implementation Phases**

### **Phase 1: Foundation (Week 1)**
1. **Setup Project Structure** - Create file organization and build system
2. **Basic HTML Structure** - Semantic markup for all components
3. **CSS Reset and Variables** - Establish design system foundation
4. **Basic Flexbox Examples** - Simple direction and alignment demos
5. **Responsive Framework** - Mobile-first approach implementation

### **Phase 2: Interactive Controls (Week 2)**
1. **Control Panel Interface** - Build property manipulation UI
2. **Live Demo Container** - Real-time flexbox visualization
3. **JavaScript Integration** - Connect controls to CSS updates
4. **Visual Feedback System** - Indicators and measurements
5. **Code Generation** - Auto-generate CSS from controls

### **Phase 3: Pattern Library (Week 3)**
1. **Navigation Patterns** - Horizontal, vertical, responsive navs
2. **Card Layouts** - Equal height, grid, masonry patterns
3. **Form Layouts** - Flexible form design patterns
4. **Media Objects** - Avatar, content, metadata layouts
5. **Complex Layouts** - Holy grail, sticky footer, sidebar layouts

### **Phase 4: Advanced Features (Week 4)**
1. **Code Editor** - Live CSS editing with syntax highlighting
2. **Preview Modes** - Device simulation and responsive testing
3. **Export Features** - Save and share flexbox patterns
4. **Performance Optimization** - Efficient CSS and animations
5. **Documentation** - Comprehensive guides and examples

### **Phase 5: Polish and Deploy (Week 5)**
1. **Cross-browser Testing** - Ensure compatibility across browsers
2. **Accessibility Audit** - WCAG compliance and screen reader support
3. **Performance Testing** - Loading times and smooth interactions
4. **Mobile Optimization** - Touch interactions and mobile UX
5. **Production Deployment** - Host and share the playground

---

## 🏁 **Learning Outcomes Checklist**

### **Flexbox Fundamentals**
- [ ] Understand flex container vs flex items
- [ ] Master flex-direction and axis concepts
- [ ] Control alignment with justify-content and align-items
- [ ] Implement wrapping with flex-wrap
- [ ] Use gap property for spacing
- [ ] Understand flex-grow, flex-shrink, and flex-basis
- [ ] Apply the flex shorthand property effectively
- [ ] Control individual item alignment with align-self
- [ ] Manipulate visual order with the order property

### **Layout Patterns**
- [ ] Build responsive navigation systems
- [ ] Create equal-height card layouts
- [ ] Implement flexible form designs
- [ ] Master the media object pattern
- [ ] Build complex multi-column layouts
- [ ] Create sticky footer layouts
- [ ] Implement flexible grid systems
- [ ] Design responsive sidebar layouts

### **Advanced Techniques**
- [ ] Combine Flexbox with CSS Grid effectively
- [ ] Implement container queries with Flexbox
- [ ] Create animation-ready flexible layouts
- [ ] Optimize Flexbox for performance
- [ ] Handle cross-browser compatibility
- [ ] Implement accessible flexible layouts
- [ ] Use Flexbox for complex spacing systems
- [ ] Create maintainable and scalable flexible designs

### **Project Skills**
- [ ] Build interactive learning tools
- [ ] Create real-time CSS manipulation interfaces
- [ ] Implement live code editing features
- [ ] Design effective visual learning aids
- [ ] Build comprehensive pattern libraries
- [ ] Create responsive device previews
- [ ] Implement export and sharing features
- [ ] Document complex technical concepts clearly

---

**Master the power of Flexbox through hands-on experimentation and build the skills to create any layout you can imagine! 🚀**

---

**[← Previous: Background](../06-Background/README.md)** | **[Next: Flexbox →](../08-Flexbox/README.md)**

---

*Flex your CSS muscles! 💪*