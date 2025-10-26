# 📍 CSS Position Property - Mastering Element Positioning

## 📋 **Learning Overview**
The CSS position property is fundamental to creating sophisticated layouts and interactive designs. Understanding positioning enables you to precisely control where elements appear on the page, create overlays, build navigation systems, and implement complex design patterns. This lesson covers all positioning methods, their behaviors, and best practices for professional web development.

### **Why Position Property Matters**
- **Layout Control** - Precisely position elements anywhere on the page
- **Interactive Design** - Create dropdowns, tooltips, modals, and overlays
- **Navigation Systems** - Build sticky headers, fixed sidebars, and floating elements
- **Visual Hierarchy** - Layer elements using z-index stacking contexts
- **Responsive Design** - Adapt positioning for different screen sizes

---

## 🎯 **Learning Objectives**

By the end of this lesson, you will:
- **Master All Position Values** - Understand static, relative, absolute, fixed, and sticky positioning
- **Control Element Flow** - Know how positioning affects document flow and other elements
- **Use Offset Properties** - Apply top, right, bottom, and left positioning coordinates
- **Manage Stacking Order** - Control layering with z-index and stacking contexts
- **Create Real-World Layouts** - Build navigation, overlays, and interactive components
- **Implement Responsive Positioning** - Adapt positioning for mobile and desktop

---

## 🏗️ **Position Property Values**

### **1. Static Positioning (Default)**

Static is the default positioning - elements follow normal document flow:

```css
/* Static positioning (default) */
.static-element {
    position: static;               /* Default value */
    /* top, right, bottom, left have no effect */
    /* z-index has no effect */
}

/* Example: Normal document flow */
.container {
    width: 100%;
    padding: 20px;
}

.box {
    position: static;               /* Default positioning */
    width: 200px;
    height: 100px;
    margin: 10px;
    background-color: #3b82f6;
    border-radius: 8px;
}

/* These offset properties are ignored with static positioning */
.static-ignored {
    position: static;
    top: 50px;                      /* Ignored */
    left: 100px;                    /* Ignored */
    z-index: 999;                   /* Ignored */
}
```

### **2. Relative Positioning**

Relative positioning moves an element relative to its normal position:

```css
/* Relative positioning */
.relative-element {
    position: relative;
    top: 20px;                      /* Move 20px down from normal position */
    left: 30px;                     /* Move 30px right from normal position */
    z-index: 1;                     /* Can use z-index */
}

/* Key characteristics of relative positioning: */
/* 1. Element keeps its space in document flow */
/* 2. Other elements behave as if this element is in its original position */
/* 3. Creates a positioning context for absolutely positioned children */

/* Example: Relative positioning use cases */
.card {
    position: relative;             /* Creates positioning context */
    padding: 20px;
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.card-badge {
    position: absolute;             /* Positioned relative to .card */
    top: -8px;
    right: -8px;
    background-color: #ef4444;
    color: white;
    padding: 4px 8px;
    border-radius: 12px;
    font-size: 12px;
}

/* Subtle positioning adjustments */
.form-label {
    position: relative;
    top: -2px;                      /* Fine-tune vertical alignment */
}

/* Icon positioning */
.input-with-icon {
    position: relative;
    display: inline-block;
}

.input-icon {
    position: absolute;
    top: 50%;
    left: 12px;
    transform: translateY(-50%);    /* Center vertically */
    color: #9ca3af;
}

.input-field {
    padding-left: 40px;             /* Make room for icon */
}
```

### **3. Absolute Positioning**

Absolute positioning removes the element from document flow and positions it relative to its nearest positioned ancestor:

```css
/* Absolute positioning */
.absolute-element {
    position: absolute;
    top: 0;                         /* Distance from top of positioned parent */
    right: 0;                       /* Distance from right of positioned parent */
    /* Element is removed from document flow */
    /* Other elements act as if this doesn't exist */
}

/* Creating positioning contexts */
.positioning-parent {
    position: relative;             /* Creates positioning context */
    width: 400px;
    height: 300px;
    background-color: #f3f4f6;
    border: 2px solid #d1d5db;
}

.absolutely-positioned {
    position: absolute;
    top: 20px;                      /* 20px from top of .positioning-parent */
    left: 20px;                     /* 20px from left of .positioning-parent */
    width: 100px;
    height: 80px;
    background-color: #ef4444;
    border-radius: 8px;
}

/* Common absolute positioning patterns */

/* Corner positioning */
.top-left {
    position: absolute;
    top: 0;
    left: 0;
}

.top-right {
    position: absolute;
    top: 0;
    right: 0;
}

.bottom-left {
    position: absolute;
    bottom: 0;
    left: 0;
}

.bottom-right {
    position: absolute;
    bottom: 0;
    right: 0;
}

/* Center positioning */
.center-absolute {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%); /* Center precisely */
}

/* Full coverage */
.overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.5);
}

/* Alternative full coverage */
.overlay-alt {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
}
```

### **4. Fixed Positioning**

Fixed positioning positions elements relative to the viewport, staying in place during scrolling:

```css
/* Fixed positioning */
.fixed-element {
    position: fixed;
    top: 0;                         /* Distance from top of viewport */
    left: 0;                        /* Distance from left of viewport */
    /* Element is removed from document flow */
    /* Stays in position during scrolling */
}

/* Common fixed positioning use cases */

/* Fixed header */
.fixed-header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;                       /* Stretch across viewport */
    height: 60px;
    background-color: white;
    border-bottom: 1px solid #e5e7eb;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    z-index: 1000;                  /* Ensure it's above other content */
}

/* Account for fixed header in body */
body {
    padding-top: 60px;              /* Prevent content from hiding under header */
}

/* Fixed sidebar */
.fixed-sidebar {
    position: fixed;
    top: 60px;                      /* Below fixed header */
    left: 0;
    bottom: 0;                      /* Stretch to bottom */
    width: 250px;
    background-color: #f8fafc;
    border-right: 1px solid #e5e7eb;
    overflow-y: auto;               /* Scroll if content overflows */
    z-index: 100;
}

/* Account for fixed sidebar in main content */
.main-content {
    margin-left: 250px;             /* Make room for sidebar */
    padding: 20px;
}

/* Fixed footer */
.fixed-footer {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    height: 50px;
    background-color: #1f2937;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

/* Floating action button */
.fab {
    position: fixed;
    bottom: 20px;
    right: 20px;
    width: 56px;
    height: 56px;
    background-color: #3b82f6;
    color: white;
    border: none;
    border-radius: 50%;
    font-size: 24px;
    cursor: pointer;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
    z-index: 1000;
    transition: all 0.3s ease;
}

.fab:hover {
    transform: scale(1.1);
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.4);
}

/* Modal overlay */
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 9999;
}

.modal-content {
    background-color: white;
    padding: 30px;
    border-radius: 12px;
    max-width: 500px;
    max-height: 80vh;
    overflow-y: auto;
    position: relative;
}
```

### **5. Sticky Positioning**

Sticky positioning is a hybrid of relative and fixed positioning:

```css
/* Sticky positioning */
.sticky-element {
    position: sticky;
    top: 0;                         /* Stick when scrolled to this position */
    /* Element is in normal flow until it hits the sticky threshold */
    /* Then it behaves like fixed positioning */
}

/* Common sticky positioning use cases */

/* Sticky navigation */
.sticky-nav {
    position: sticky;
    top: 0;                         /* Stick to top of viewport */
    background-color: white;
    border-bottom: 1px solid #e5e7eb;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    z-index: 100;
    transition: box-shadow 0.3s ease;
}

/* Enhanced sticky nav with scroll effect */
.sticky-nav.scrolled {
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

/* Sticky sidebar within content */
.content-area {
    display: flex;
    gap: 30px;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

.main-article {
    flex: 1;
    min-width: 0;                   /* Allow shrinking */
}

.sticky-sidebar {
    position: sticky;
    top: 20px;                      /* Stick 20px from top */
    flex-shrink: 0;
    width: 300px;
    height: fit-content;            /* Only as tall as content */
    background-color: #f8fafc;
    padding: 20px;
    border-radius: 8px;
}

/* Sticky table headers */
.table-container {
    height: 400px;
    overflow-y: auto;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
}

.sticky-table thead th {
    position: sticky;
    top: 0;
    background-color: #f9fafb;
    border-bottom: 2px solid #e5e7eb;
    z-index: 10;
}

/* Sticky section headers */
.section-header {
    position: sticky;
    top: 60px;                      /* Below fixed main header */
    background-color: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(8px);
    padding: 15px 0;
    margin-bottom: 20px;
    border-bottom: 1px solid #e5e7eb;
    z-index: 50;
}

/* Sticky call-to-action */
.sticky-cta {
    position: sticky;
    bottom: 20px;
    background-color: #3b82f6;
    color: white;
    padding: 15px 20px;
    border-radius: 8px;
    text-align: center;
    margin-top: 20px;
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}
```

---

## 📐 **Offset Properties**

Offset properties (top, right, bottom, left) work with positioned elements:

### **1. Understanding Offset Directions**

```css
/* Offset properties define distance FROM the specified edge */
.positioned-element {
    position: absolute;

    /* Distance FROM the top edge of the containing block */
    top: 20px;                      /* 20px down from top */

    /* Distance FROM the right edge of the containing block */
    right: 30px;                    /* 30px in from right */

    /* Distance FROM the bottom edge of the containing block */
    bottom: 40px;                   /* 40px up from bottom */

    /* Distance FROM the left edge of the containing block */
    left: 50px;                     /* 50px in from left */
}
```

### **2. Offset Property Combinations**

```css
/* Different combination patterns */

/* Top-left positioning */
.top-left {
    position: absolute;
    top: 0;
    left: 0;
}

/* Bottom-right positioning */
.bottom-right {
    position: absolute;
    bottom: 0;
    right: 0;
}

/* Stretch horizontally */
.stretch-horizontal {
    position: absolute;
    top: 20px;
    left: 0;
    right: 0;                       /* Stretches from left to right */
    height: 50px;
}

/* Stretch vertically */
.stretch-vertical {
    position: absolute;
    top: 0;
    bottom: 0;                      /* Stretches from top to bottom */
    left: 20px;
    width: 200px;
}

/* Full coverage */
.full-coverage {
    position: absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;                        /* Covers entire positioned parent */
}

/* Centered with offset properties */
.centered-offset {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 200px;
    height: 100px;
    margin-top: -50px;              /* Half of height */
    margin-left: -100px;            /* Half of width */
}

/* Modern centering with transform */
.centered-transform {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%); /* Modern centering technique */
}
```

### **3. Responsive Offset Properties**

```css
/* Responsive positioning */
.responsive-positioned {
    position: absolute;
    top: 20px;
    right: 20px;
}

/* Adjust for different screen sizes */
@media (max-width: 768px) {
    .responsive-positioned {
        top: 10px;
        right: 10px;
        /* Closer to edges on mobile */
    }
}

@media (max-width: 480px) {
    .responsive-positioned {
        position: static;           /* Remove positioning on very small screens */
    }
}

/* Dynamic positioning with CSS custom properties */
:root {
    --header-height: 60px;
    --sidebar-width: 250px;
}

.dynamic-positioned {
    position: fixed;
    top: var(--header-height);
    left: var(--sidebar-width);
}

/* Adjust custom properties for mobile */
@media (max-width: 768px) {
    :root {
        --header-height: 50px;
        --sidebar-width: 0px;       /* Hide sidebar on mobile */
    }
}
```

---

## 🎢 **Z-Index and Stacking Contexts**

Z-index controls the stacking order of positioned elements:

### **1. Basic Z-Index Usage**

```css
/* Z-index only works on positioned elements */
.layered-element {
    position: relative;             /* Must be positioned */
    z-index: 10;                    /* Higher values appear on top */
}

/* Stacking order examples */
.layer-bottom {
    position: absolute;
    z-index: 1;                     /* Bottom layer */
    background-color: #ef4444;
}

.layer-middle {
    position: absolute;
    z-index: 5;                     /* Middle layer */
    background-color: #3b82f6;
}

.layer-top {
    position: absolute;
    z-index: 10;                    /* Top layer */
    background-color: #10b981;
}

/* Common z-index scale */
:root {
    --z-dropdown: 1000;
    --z-sticky: 1020;
    --z-fixed: 1030;
    --z-modal-backdrop: 1040;
    --z-modal: 1050;
    --z-popover: 1060;
    --z-tooltip: 1070;
}
```

### **2. Stacking Contexts**

Certain CSS properties create new stacking contexts:

```css
/* Properties that create stacking contexts: */

/* 1. position: fixed or sticky */
.fixed-context {
    position: fixed;                /* Creates stacking context */
    /* z-index is relative to other fixed elements */
}

/* 2. z-index other than auto on positioned elements */
.positioned-context {
    position: relative;
    z-index: 1;                     /* Creates stacking context */
}

/* 3. opacity less than 1 */
.opacity-context {
    opacity: 0.9;                   /* Creates stacking context */
}

/* 4. transform other than none */
.transform-context {
    transform: translateZ(0);       /* Creates stacking context */
}

/* 5. filter other than none */
.filter-context {
    filter: blur(2px);              /* Creates stacking context */
}

/* 6. isolation: isolate */
.isolation-context {
    isolation: isolate;             /* Explicitly creates stacking context */
}

/* 7. mix-blend-mode other than normal */
.blend-context {
    mix-blend-mode: multiply;       /* Creates stacking context */
}

/* 8. flexbox/grid children with z-index */
.flex-container {
    display: flex;
}

.flex-child {
    z-index: 1;                     /* Creates stacking context in flex child */
}
```

### **3. Practical Stacking Examples**

```css
/* Modal system with proper stacking */
.modal-system {
    /* Page content */
    position: relative;
    z-index: 1;
}

.modal-backdrop {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.7);
    z-index: var(--z-modal-backdrop);
}

.modal {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background-color: white;
    border-radius: 12px;
    padding: 30px;
    z-index: var(--z-modal);
}

.modal-close {
    position: absolute;
    top: 15px;
    right: 15px;
    z-index: calc(var(--z-modal) + 1); /* Above modal content */
}

/* Dropdown system */
.dropdown {
    position: relative;
    display: inline-block;
}

.dropdown-toggle {
    padding: 8px 16px;
    background-color: #3b82f6;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}

.dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    min-width: 200px;
    background-color: white;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    z-index: var(--z-dropdown);
    opacity: 0;
    visibility: hidden;
    transform: translateY(-10px);
    transition: all 0.2s ease;
}

.dropdown.open .dropdown-menu {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
}

/* Tooltip system */
.tooltip-trigger {
    position: relative;
    display: inline-block;
}

.tooltip {
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    background-color: #1f2937;
    color: white;
    padding: 8px 12px;
    border-radius: 6px;
    font-size: 14px;
    white-space: nowrap;
    z-index: var(--z-tooltip);
    opacity: 0;
    visibility: hidden;
    transition: all 0.2s ease;
}

.tooltip::after {
    content: '';
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: #1f2937;
}

.tooltip-trigger:hover .tooltip {
    opacity: 1;
    visibility: visible;
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Complete Navigation System**

```html
<header class="header">
    <nav class="navbar">
        <div class="navbar-brand">
            <a href="#" class="brand-link">Brand</a>
        </div>

        <ul class="navbar-menu">
            <li class="nav-item dropdown">
                <a href="#" class="nav-link dropdown-toggle">Products</a>
                <ul class="dropdown-menu">
                    <li><a href="#" class="dropdown-link">Product 1</a></li>
                    <li><a href="#" class="dropdown-link">Product 2</a></li>
                    <li><a href="#" class="dropdown-link">Product 3</a></li>
                </ul>
            </li>
            <li class="nav-item">
                <a href="#" class="nav-link">About</a>
            </li>
            <li class="nav-item">
                <a href="#" class="nav-link">Contact</a>
            </li>
        </ul>

        <div class="navbar-actions">
            <button class="search-toggle">🔍</button>
            <button class="menu-toggle">☰</button>
        </div>
    </nav>

    <div class="search-bar">
        <input type="text" placeholder="Search...">
        <button class="search-close">×</button>
    </div>
</header>

<main class="main-content">
    <p>Main content goes here...</p>
</main>
```

```css
/* Complete navigation system */
:root {
    --header-height: 60px;
    --z-header: 1000;
    --z-dropdown: 1010;
    --z-search: 1020;
}

/* Fixed header */
.header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    height: var(--header-height);
    background-color: white;
    border-bottom: 1px solid #e5e7eb;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    z-index: var(--z-header);
}

/* Account for fixed header */
.main-content {
    padding-top: var(--header-height);
    padding: calc(var(--header-height) + 20px) 20px 20px;
}

/* Navbar layout */
.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 100%;
    padding: 0 20px;
    position: relative;
}

.navbar-brand .brand-link {
    font-size: 24px;
    font-weight: bold;
    color: #1f2937;
    text-decoration: none;
}

/* Navigation menu */
.navbar-menu {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
    gap: 30px;
}

.nav-link {
    color: #6b7280;
    text-decoration: none;
    padding: 8px 0;
    transition: color 0.2s ease;
}

.nav-link:hover {
    color: #3b82f6;
}

/* Dropdown positioning */
.dropdown {
    position: relative;
}

.dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    min-width: 200px;
    background-color: white;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    list-style: none;
    margin: 0;
    padding: 8px 0;
    z-index: var(--z-dropdown);
    opacity: 0;
    visibility: hidden;
    transform: translateY(-10px);
    transition: all 0.2s ease;
}

.dropdown:hover .dropdown-menu {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
}

.dropdown-link {
    display: block;
    padding: 8px 16px;
    color: #374151;
    text-decoration: none;
    transition: background-color 0.2s ease;
}

.dropdown-link:hover {
    background-color: #f3f4f6;
}

/* Navbar actions */
.navbar-actions {
    display: flex;
    align-items: center;
    gap: 15px;
}

.search-toggle,
.menu-toggle {
    background: none;
    border: none;
    font-size: 18px;
    cursor: pointer;
    padding: 8px;
    border-radius: 6px;
    transition: background-color 0.2s ease;
}

.search-toggle:hover,
.menu-toggle:hover {
    background-color: #f3f4f6;
}

/* Search bar overlay */
.search-bar {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 100%;
    background-color: white;
    display: flex;
    align-items: center;
    padding: 0 20px;
    z-index: var(--z-search);
    transform: translateY(-100%);
    transition: transform 0.3s ease;
}

.search-bar.active {
    transform: translateY(0);
}

.search-bar input {
    flex: 1;
    border: none;
    outline: none;
    font-size: 16px;
    padding: 8px 0;
}

.search-close {
    background: none;
    border: none;
    font-size: 24px;
    cursor: pointer;
    padding: 8px;
    margin-left: 10px;
}

/* Mobile responsiveness */
@media (max-width: 768px) {
    .navbar-menu {
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background-color: white;
        border-top: 1px solid #e5e7eb;
        flex-direction: column;
        padding: 20px;
        gap: 0;
        transform: translateY(-100%);
        opacity: 0;
        visibility: hidden;
        transition: all 0.3s ease;
    }

    .navbar-menu.active {
        transform: translateY(0);
        opacity: 1;
        visibility: visible;
    }

    .nav-item {
        border-bottom: 1px solid #f3f4f6;
        padding: 15px 0;
    }

    .nav-item:last-child {
        border-bottom: none;
    }

    .dropdown-menu {
        position: static;
        opacity: 1;
        visibility: visible;
        transform: none;
        box-shadow: none;
        border: none;
        margin-top: 10px;
        padding-left: 20px;
    }
}
```

### **Example 2: Modal System with Overlay**

```html
<div class="page-content">
    <h1>Page Content</h1>
    <button class="open-modal" data-modal="modal1">Open Modal 1</button>
    <button class="open-modal" data-modal="modal2">Open Modal 2</button>
</div>

<div id="modal1" class="modal">
    <div class="modal-backdrop"></div>
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Modal Title</h3>
                <button class="modal-close" data-close="modal1">×</button>
            </div>
            <div class="modal-body">
                <p>This is the modal content. You can put any content here.</p>
                <button class="open-modal" data-modal="modal2">Open Another Modal</button>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" data-close="modal1">Cancel</button>
                <button class="btn btn-primary">Save</button>
            </div>
        </div>
    </div>
</div>

<div id="modal2" class="modal">
    <div class="modal-backdrop"></div>
    <div class="modal-dialog modal-dialog-small">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Confirmation</h3>
                <button class="modal-close" data-close="modal2">×</button>
            </div>
            <div class="modal-body">
                <p>Are you sure you want to proceed?</p>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" data-close="modal2">No</button>
                <button class="btn btn-danger">Yes, Delete</button>
            </div>
        </div>
    </div>
</div>
```

```css
/* Modal system with proper positioning and stacking */
:root {
    --z-modal-backdrop: 1040;
    --z-modal: 1050;
}

/* Modal base styles */
.modal {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: var(--z-modal);
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
}

.modal.active {
    opacity: 1;
    visibility: visible;
}

/* Modal backdrop */
.modal-backdrop {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.7);
    z-index: var(--z-modal-backdrop);
}

/* Modal dialog */
.modal-dialog {
    position: relative;
    background-color: white;
    border-radius: 12px;
    max-width: 500px;
    max-height: 90vh;
    width: 90%;
    overflow: hidden;
    box-shadow: 0 20px 25px rgba(0, 0, 0, 0.3);
    transform: scale(0.7) translateY(-50px);
    transition: transform 0.3s ease;
    z-index: calc(var(--z-modal-backdrop) + 1);
}

.modal.active .modal-dialog {
    transform: scale(1) translateY(0);
}

.modal-dialog-small {
    max-width: 400px;
}

/* Modal content areas */
.modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px 20px 0;
    border-bottom: 1px solid #e5e7eb;
    padding-bottom: 15px;
    margin-bottom: 20px;
}

.modal-header h3 {
    margin: 0;
    font-size: 20px;
    font-weight: 600;
    color: #1f2937;
}

.modal-close {
    background: none;
    border: none;
    font-size: 24px;
    color: #6b7280;
    cursor: pointer;
    padding: 5px;
    border-radius: 6px;
    transition: all 0.2s ease;
}

.modal-close:hover {
    background-color: #f3f4f6;
    color: #374151;
}

.modal-body {
    padding: 0 20px;
    overflow-y: auto;
    max-height: 60vh;
}

.modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    padding: 20px;
    padding-top: 15px;
    border-top: 1px solid #e5e7eb;
    margin-top: 20px;
}

/* Button styles */
.btn {
    padding: 8px 16px;
    border: none;
    border-radius: 6px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s ease;
}

.btn-primary {
    background-color: #3b82f6;
    color: white;
}

.btn-primary:hover {
    background-color: #2563eb;
}

.btn-secondary {
    background-color: #6b7280;
    color: white;
}

.btn-secondary:hover {
    background-color: #4b5563;
}

.btn-danger {
    background-color: #ef4444;
    color: white;
}

.btn-danger:hover {
    background-color: #dc2626;
}

/* Prevent body scroll when modal is open */
body.modal-open {
    overflow: hidden;
}

/* Multiple modal support */
.modal.modal-stacked {
    z-index: calc(var(--z-modal) + 10);
}

.modal.modal-stacked .modal-backdrop {
    background-color: rgba(0, 0, 0, 0.3); /* Lighter backdrop for stacked modals */
}

/* Responsive modal */
@media (max-width: 768px) {
    .modal-dialog {
        margin: 20px;
        max-height: calc(100vh - 40px);
        width: calc(100% - 40px);
    }

    .modal-header,
    .modal-body,
    .modal-footer {
        padding-left: 15px;
        padding-right: 15px;
    }
}
```

### **Example 3: Sticky Sidebar with Table of Contents**

```html
<div class="page-layout">
    <main class="main-content">
        <article class="article">
            <h1 id="section-1">Introduction</h1>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit...</p>

            <h2 id="section-2">Getting Started</h2>
            <p>Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua...</p>

            <h2 id="section-3">Advanced Topics</h2>
            <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco...</p>

            <h3 id="section-3-1">Subsection 3.1</h3>
            <p>Duis aute irure dolor in reprehenderit in voluptate velit esse...</p>

            <h3 id="section-3-2">Subsection 3.2</h3>
            <p>Excepteur sint occaecat cupidatat non proident, sunt in culpa...</p>

            <h2 id="section-4">Conclusion</h2>
            <p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem...</p>
        </article>
    </main>

    <aside class="sidebar">
        <nav class="table-of-contents">
            <h3>Table of Contents</h3>
            <ul class="toc-list">
                <li><a href="#section-1" class="toc-link">Introduction</a></li>
                <li><a href="#section-2" class="toc-link">Getting Started</a></li>
                <li>
                    <a href="#section-3" class="toc-link">Advanced Topics</a>
                    <ul class="toc-sublist">
                        <li><a href="#section-3-1" class="toc-link">Subsection 3.1</a></li>
                        <li><a href="#section-3-2" class="toc-link">Subsection 3.2</a></li>
                    </ul>
                </li>
                <li><a href="#section-4" class="toc-link">Conclusion</a></li>
            </ul>
        </nav>

        <div class="sidebar-widget">
            <h4>Related Articles</h4>
            <ul>
                <li><a href="#">Article 1</a></li>
                <li><a href="#">Article 2</a></li>
                <li><a href="#">Article 3</a></li>
            </ul>
        </div>
    </aside>
</div>

<div class="scroll-to-top">
    <button class="scroll-top-btn">↑</button>
</div>
```

```css
/* Sticky sidebar layout */
.page-layout {
    display: flex;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    gap: 40px;
    align-items: flex-start;
}

.main-content {
    flex: 1;
    min-width: 0; /* Allow shrinking */
}

.article {
    line-height: 1.6;
}

.article h1,
.article h2,
.article h3 {
    margin-top: 2em;
    margin-bottom: 0.5em;
    scroll-margin-top: 20px; /* Account for sticky positioning */
}

.article h1 {
    font-size: 2.5rem;
    color: #1f2937;
    margin-top: 0;
}

.article h2 {
    font-size: 2rem;
    color: #374151;
}

.article h3 {
    font-size: 1.5rem;
    color: #4b5563;
}

.article p {
    margin-bottom: 1.5em;
    color: #6b7280;
}

/* Sticky sidebar */
.sidebar {
    flex-shrink: 0;
    width: 280px;
    position: sticky;
    top: 20px;
    height: fit-content;
    max-height: calc(100vh - 40px);
    overflow-y: auto;
}

/* Table of contents */
.table-of-contents {
    background-color: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 20px;
    margin-bottom: 30px;
}

.table-of-contents h3 {
    margin: 0 0 15px 0;
    font-size: 18px;
    color: #1f2937;
}

.toc-list {
    list-style: none;
    margin: 0;
    padding: 0;
}

.toc-list li {
    margin-bottom: 8px;
}

.toc-link {
    display: block;
    padding: 5px 0;
    color: #6b7280;
    text-decoration: none;
    font-size: 14px;
    border-left: 3px solid transparent;
    padding-left: 10px;
    transition: all 0.2s ease;
}

.toc-link:hover {
    color: #3b82f6;
    border-left-color: #3b82f6;
}

.toc-link.active {
    color: #3b82f6;
    border-left-color: #3b82f6;
    background-color: rgba(59, 130, 246, 0.1);
    font-weight: 500;
}

.toc-sublist {
    list-style: none;
    margin: 8px 0 0 0;
    padding: 0;
}

.toc-sublist .toc-link {
    padding-left: 25px;
    font-size: 13px;
}

/* Sidebar widget */
.sidebar-widget {
    background-color: white;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 20px;
}

.sidebar-widget h4 {
    margin: 0 0 15px 0;
    font-size: 16px;
    color: #1f2937;
}

.sidebar-widget ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

.sidebar-widget li {
    margin-bottom: 8px;
}

.sidebar-widget a {
    color: #6b7280;
    text-decoration: none;
    font-size: 14px;
    transition: color 0.2s ease;
}

.sidebar-widget a:hover {
    color: #3b82f6;
}

/* Scroll to top button */
.scroll-to-top {
    position: fixed;
    bottom: 30px;
    right: 30px;
    z-index: 1000;
}

.scroll-top-btn {
    width: 50px;
    height: 50px;
    background-color: #3b82f6;
    color: white;
    border: none;
    border-radius: 50%;
    font-size: 20px;
    cursor: pointer;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    opacity: 0;
    visibility: hidden;
    transform: translateY(20px);
    transition: all 0.3s ease;
}

.scroll-top-btn:hover {
    background-color: #2563eb;
    transform: translateY(0) scale(1.1);
}

.scroll-to-top.visible .scroll-top-btn {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
}

/* Responsive adjustments */
@media (max-width: 1024px) {
    .page-layout {
        flex-direction: column;
    }

    .sidebar {
        position: static;
        width: 100%;
        order: -1; /* Move sidebar above content */
    }

    .table-of-contents {
        background-color: #f1f5f9;
    }
}

@media (max-width: 768px) {
    .page-layout {
        padding: 15px;
        gap: 20px;
    }

    .scroll-to-top {
        bottom: 20px;
        right: 20px;
    }

    .scroll-top-btn {
        width: 45px;
        height: 45px;
        font-size: 18px;
    }
}
```

---

## 🏁 **Summary**

The CSS position property is essential for creating sophisticated layouts and interactive designs. Key takeaways:

### **Position Values**
- **Static** - Default positioning, follows normal document flow
- **Relative** - Positioned relative to normal position, creates positioning context
- **Absolute** - Positioned relative to nearest positioned ancestor, removed from flow
- **Fixed** - Positioned relative to viewport, stays in place during scrolling
- **Sticky** - Hybrid of relative and fixed, "sticks" when scrolling reaches threshold

### **Key Concepts**
- **Document Flow** - How positioning affects element layout and other elements
- **Positioning Context** - Established by positioned elements for absolutely positioned children
- **Offset Properties** - top, right, bottom, left define position from container edges
- **Stacking Contexts** - Created by various CSS properties, control z-index behavior
- **Z-Index** - Controls stacking order of positioned elements

### **Best Practices**
- Use **relative positioning** to create positioning contexts for children
- Apply **absolute positioning** for overlays, badges, and precise element placement
- Implement **fixed positioning** for headers, sidebars, and floating action buttons
- Utilize **sticky positioning** for table headers and navigation that follows scroll
- Manage **z-index values** systematically with CSS custom properties
- Consider **mobile responsiveness** when using positioning

### **Common Use Cases**
- Navigation systems with dropdowns and sticky headers
- Modal dialogs and overlay systems
- Tooltip and popover positioning
- Image badges and notification indicators
- Responsive sidebar layouts
- Scroll-to-top buttons and floating elements

### **Next Steps**
- Practice combining different position values in complex layouts
- Learn advanced stacking context management
- Master responsive positioning techniques
- Explore CSS Grid and Flexbox as positioning alternatives
- Study performance implications of different positioning methods

---

**[← Previous: CSS Priority](../05-CSS-Priority/README.md)** | **[Next: Background →](../07-Background/README.md)**

---

*Master positioning, master layout control! 📍*