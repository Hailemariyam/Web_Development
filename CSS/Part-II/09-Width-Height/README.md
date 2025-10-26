# 📐 CSS Width & Height - Mastering Element Dimensions

## 📋 **Learning Overview**
Width and height properties are fundamental to CSS layout, controlling how elements occupy space on the page. Understanding these properties enables you to create precise layouts, responsive designs, and control element sizing behavior. This lesson covers everything from basic sizing to advanced techniques like aspect ratios and intrinsic sizing.

### **Why Width & Height Matter**
- **Layout Control** - Define precise element dimensions and spacing
- **Responsive Design** - Create layouts that adapt to different screen sizes
- **Content Management** - Ensure content fits appropriately within containers
- **Visual Hierarchy** - Use size to establish importance and relationships
- **Performance** - Prevent layout shifts and optimize rendering
- **User Experience** - Create consistent and predictable interfaces

---

## 🎯 **Learning Objectives**

By the end of this lesson, you will:
- **Master Basic Sizing** - Use width, height, and their variations effectively
- **Implement Responsive Dimensions** - Create fluid layouts with relative units
- **Control Box Sizing** - Understand content-box vs border-box behavior
- **Apply Min/Max Constraints** - Set boundaries for element dimensions
- **Use Modern Sizing** - Leverage fit-content, min-content, and max-content
- **Create Aspect Ratios** - Maintain proportional element relationships

---

## 📏 **Width Property**

Width controls the horizontal dimension of elements:

### **1. Width Units and Values**

```css
/* Fixed width units */
.fixed-widths {
    width: 300px;                   /* Pixels - absolute unit */
    width: 20em;                    /* Em - relative to font size */
    width: 15rem;                   /* Rem - relative to root font size */
    width: 2in;                     /* Inches - print media */
    width: 5cm;                     /* Centimeters - print media */
}

/* Percentage widths */
.percentage-widths {
    width: 100%;                    /* Full width of parent */
    width: 50%;                     /* Half width of parent */
    width: 33.333%;                 /* One third of parent */
    width: 66.667%;                 /* Two thirds of parent */
    width: 75%;                     /* Three quarters of parent */
}

/* Viewport units */
.viewport-widths {
    width: 100vw;                   /* Full viewport width */
    width: 50vw;                    /* Half viewport width */
    width: 80vw;                    /* 80% of viewport width */
    width: 100vi;                   /* Inline direction (horizontal in LTR) */
    width: 100vb;                   /* Block direction (vertical in LTR) */
}

/* Intrinsic sizing keywords */
.intrinsic-widths {
    width: auto;                    /* Browser default calculation */
    width: max-content;             /* Width of content at maximum */
    width: min-content;             /* Width of content at minimum */
    width: fit-content;             /* Shrink-wrap to content */
    width: stretch;                 /* Fill available space */
}

/* CSS custom properties for consistent widths */
:root {
    --width-xs: 20rem;              /* 320px */
    --width-sm: 24rem;              /* 384px */
    --width-md: 28rem;              /* 448px */
    --width-lg: 32rem;              /* 512px */
    --width-xl: 36rem;              /* 576px */
    --width-2xl: 42rem;             /* 672px */
    --width-3xl: 48rem;             /* 768px */
    --width-4xl: 56rem;             /* 896px */
    --width-5xl: 64rem;             /* 1024px */
    --width-6xl: 72rem;             /* 1152px */
    --width-7xl: 80rem;             /* 1280px */
    --width-full: 100%;
    --width-screen: 100vw;
}

/* Semantic width classes */
.width-container {
    width: var(--width-4xl);
    max-width: 100%;
    margin: 0 auto;
}

.width-content {
    width: var(--width-3xl);
    max-width: 100%;
}

.width-sidebar {
    width: var(--width-xs);
}
```

### **2. Responsive Width Techniques**

```css
/* Mobile-first responsive widths */
.responsive-container {
    width: 100%;                    /* Mobile default */
    padding: 1rem;
}

@media (min-width: 640px) {
    .responsive-container {
        width: 90%;                 /* Tablet */
        max-width: 640px;
    }
}

@media (min-width: 768px) {
    .responsive-container {
        width: 80%;                 /* Small desktop */
        max-width: 768px;
    }
}

@media (min-width: 1024px) {
    .responsive-container {
        width: 70%;                 /* Large desktop */
        max-width: 1024px;
    }
}

/* Fluid width with clamp() */
.fluid-container {
    width: clamp(300px, 90vw, 1200px);
    /* Min: 300px, Preferred: 90vw, Max: 1200px */
}

.responsive-grid-item {
    width: clamp(250px, calc(50% - 1rem), 400px);
    /* Responsive grid item with constraints */
}

/* Container queries (when supported) */
@container (min-width: 400px) {
    .container-responsive {
        width: 50%;
    }
}

@container (min-width: 600px) {
    .container-responsive {
        width: 33.333%;
    }
}

/* Dynamic width with CSS custom properties */
.dynamic-width {
    width: var(--dynamic-width, 100%);
}

/* Breakpoint-specific widths */
.breakpoint-widths {
    width: 100%;                    /* Default full width */
}

@media (min-width: 640px) {
    .breakpoint-widths {
        width: calc(50% - 0.5rem);  /* Two columns with gap */
    }
}

@media (min-width: 1024px) {
    .breakpoint-widths {
        width: calc(33.333% - 1rem); /* Three columns with gap */
    }
}
```

### **3. Advanced Width Techniques**

```css
/* Content-based width sizing */
.content-based {
    width: max-content;             /* Shrink to content width */
    max-width: 100%;                /* Prevent overflow */
}

.min-content-width {
    width: min-content;             /* Minimum possible width */
}

.fit-content-width {
    width: fit-content;             /* Shrink-wrap to content */
    margin: 0 auto;                 /* Center the element */
}

/* Calculated widths */
.calculated-widths {
    width: calc(100% - 2rem);       /* Full width minus padding */
    width: calc(50% - 1rem);        /* Half width minus gap */
    width: calc(100vw - 200px);     /* Viewport minus sidebar */
    width: calc(var(--container-width) - var(--spacing));
}

/* CSS Grid and Flexbox width control */
.grid-item {
    width: 100%;                    /* Take full grid cell */
}

.flex-item {
    width: 0;                       /* Allow flex to control size */
    flex: 1;                        /* Grow to fill space */
}

.flex-fixed {
    width: 200px;                   /* Fixed width in flex container */
    flex: none;                     /* Don't grow or shrink */
}

/* Logical width properties */
.logical-width {
    inline-size: 300px;             /* Logical width (horizontal in LTR) */
    block-size: 200px;              /* Logical height (vertical in LTR) */
}

/* Width with aspect ratio */
.aspect-ratio-width {
    width: 400px;
    aspect-ratio: 16/9;             /* Height calculated automatically */
}
```

---

## 📐 **Height Property**

Height controls the vertical dimension of elements:

### **1. Height Units and Values**

```css
/* Fixed height units */
.fixed-heights {
    height: 200px;                  /* Pixels - absolute unit */
    height: 10em;                   /* Em - relative to font size */
    height: 12rem;                  /* Rem - relative to root font size */
    height: 3in;                    /* Inches - print media */
    height: 8cm;                    /* Centimeters - print media */
}

/* Percentage heights */
.percentage-heights {
    height: 100%;                   /* Full height of parent */
    height: 50%;                    /* Half height of parent */
    height: 75%;                    /* Three quarters of parent */
}

/* Note: Percentage heights require parent with defined height */
html, body {
    height: 100%;                   /* Enable percentage heights */
}

.full-height-container {
    height: 100%;                   /* Now percentage heights work */
}

/* Viewport units */
.viewport-heights {
    height: 100vh;                  /* Full viewport height */
    height: 50vh;                   /* Half viewport height */
    height: 80vh;                   /* 80% of viewport height */
    height: 100dvh;                 /* Dynamic viewport height (mobile-aware) */
    height: 100svh;                 /* Small viewport height */
    height: 100lvh;                 /* Large viewport height */
}

/* Intrinsic sizing keywords */
.intrinsic-heights {
    height: auto;                   /* Content-based height */
    height: max-content;            /* Height of content at maximum */
    height: min-content;            /* Height of content at minimum */
    height: fit-content;            /* Shrink-wrap to content */
}

/* CSS custom properties for consistent heights */
:root {
    --height-xs: 4rem;              /* 64px */
    --height-sm: 6rem;              /* 96px */
    --height-md: 8rem;              /* 128px */
    --height-lg: 12rem;             /* 192px */
    --height-xl: 16rem;             /* 256px */
    --height-2xl: 20rem;            /* 320px */
    --height-3xl: 24rem;            /* 384px */
    --height-screen: 100vh;
    --height-full: 100%;
}

/* Semantic height classes */
.height-header {
    height: var(--height-md);
}

.height-hero {
    height: var(--height-screen);
}

.height-card {
    height: var(--height-lg);
}
```

### **2. Responsive Height Techniques**

```css
/* Mobile-first responsive heights */
.responsive-hero {
    height: 60vh;                   /* Mobile height */
    min-height: 400px;              /* Minimum height constraint */
}

@media (min-width: 768px) {
    .responsive-hero {
        height: 80vh;               /* Tablet height */
        min-height: 500px;
    }
}

@media (min-width: 1024px) {
    .responsive-hero {
        height: 100vh;              /* Desktop full height */
        min-height: 600px;
    }
}

/* Fluid height with clamp() */
.fluid-hero {
    height: clamp(400px, 80vh, 800px);
    /* Min: 400px, Preferred: 80vh, Max: 800px */
}

.responsive-section {
    height: clamp(200px, 50vh, 600px);
    /* Responsive section height */
}

/* Dynamic viewport units for mobile */
.mobile-aware-height {
    height: 100dvh;                 /* Dynamic viewport height */
    /* Adapts to mobile browser UI changes */
}

.safe-area-height {
    height: calc(100vh - env(safe-area-inset-top) - env(safe-area-inset-bottom));
    /* Account for mobile safe areas */
}

/* Container-based heights */
.container-height {
    height: 100%;
    min-height: 0;                  /* Allow shrinking in flex containers */
}

/* Aspect ratio-based heights */
.aspect-height {
    width: 100%;
    aspect-ratio: 16/9;             /* Height calculated from width */
}

.square-height {
    width: 300px;
    aspect-ratio: 1;                /* Square dimensions */
}
```

### **3. Height Layout Patterns**

```css
/* Full-height layouts */
.full-height-app {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.app-header {
    height: 60px;                   /* Fixed header height */
    flex: none;
}

.app-content {
    flex: 1;                        /* Take remaining space */
    overflow-y: auto;               /* Scroll if needed */
}

.app-footer {
    height: 40px;                   /* Fixed footer height */
    flex: none;
}

/* Grid-based height layouts */
.grid-layout {
    display: grid;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

.grid-header { /* Auto height based on content */ }
.grid-main { /* Takes remaining space */ }
.grid-footer { /* Auto height based on content */ }

/* Sticky sidebar with height */
.sidebar-layout {
    display: flex;
    min-height: 100vh;
}

.sidebar {
    width: 250px;
    height: 100vh;
    position: sticky;
    top: 0;
    overflow-y: auto;
}

.main-content {
    flex: 1;
    min-width: 0;                   /* Prevent flex item overflow */
}

/* Equal height cards */
.card-container {
    display: flex;
    gap: 1rem;
}

.card {
    flex: 1;
    height: auto;                   /* All cards same height */
    display: flex;
    flex-direction: column;
}

.card-content {
    flex: 1;                        /* Content takes available space */
}

/* Scrollable content areas */
.scrollable-content {
    height: 400px;
    overflow-y: auto;
    overflow-x: hidden;
}

.chat-container {
    height: 60vh;
    display: flex;
    flex-direction: column;
}

.chat-messages {
    flex: 1;
    overflow-y: auto;
    padding: 1rem;
}

.chat-input {
    height: 60px;
    flex: none;
}
```

---

## 📦 **Box Sizing**

Box sizing determines how width and height are calculated:

### **1. Box Sizing Models**

```css
/* Content-box (default) */
.content-box {
    box-sizing: content-box;        /* Width/height = content only */
    width: 300px;
    padding: 20px;
    border: 2px solid #ccc;
    /* Total width = 300px + 20px + 20px + 2px + 2px = 344px */
}

/* Border-box (modern standard) */
.border-box {
    box-sizing: border-box;         /* Width/height includes padding & border */
    width: 300px;
    padding: 20px;
    border: 2px solid #ccc;
    /* Total width = 300px (padding and border included) */
}

/* Global border-box reset (recommended) */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* Inheritance-based reset */
html {
    box-sizing: border-box;
}

*, *:before, *:after {
    box-sizing: inherit;
}

/* Component-specific box sizing */
.legacy-component {
    box-sizing: content-box;        /* Override for legacy components */
}

.modern-component {
    box-sizing: border-box;         /* Modern predictable sizing */
}
```

### **2. Box Sizing Practical Examples**

```css
/* Form input styling with border-box */
.form-input {
    box-sizing: border-box;
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #d1d5db;
    border-radius: 6px;
    font-size: 1rem;
    /* Width includes padding and border */
}

.form-input:focus {
    border-color: #3b82f6;
    outline: none;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

/* Card component with predictable sizing */
.card {
    box-sizing: border-box;
    width: 100%;
    max-width: 400px;
    padding: 1.5rem;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    background: white;
    /* Total dimensions are predictable */
}

/* Button sizing with border-box */
.button {
    box-sizing: border-box;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.75rem 1.5rem;
    border: 2px solid transparent;
    border-radius: 6px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.2s ease;
}

.button-primary {
    background-color: #3b82f6;
    color: white;
}

.button-secondary {
    background-color: transparent;
    border-color: #3b82f6;
    color: #3b82f6;
}

/* Grid items with consistent sizing */
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}

.grid-item {
    box-sizing: border-box;
    padding: 1rem;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
    /* All items size consistently */
}
```

---

## 🔄 **Min/Max Width & Height**

Constraints that set boundaries on element dimensions:

### **1. Min-Width and Max-Width**

```css
/* Basic min/max width constraints */
.constrained-container {
    width: 100%;
    min-width: 300px;               /* Never smaller than 300px */
    max-width: 1200px;              /* Never larger than 1200px */
    margin: 0 auto;                 /* Center the container */
}

/* Responsive image constraints */
.responsive-image {
    width: 100%;
    max-width: 100%;                /* Prevent overflow */
    height: auto;                   /* Maintain aspect ratio */
}

.constrained-image {
    width: 100%;
    min-width: 200px;               /* Minimum readable size */
    max-width: 600px;               /* Maximum for layout */
    height: auto;
}

/* Content width constraints */
.content-area {
    width: 100%;
    min-width: 0;                   /* Allow shrinking in flex */
    max-width: 65ch;                /* Optimal reading width */
    margin: 0 auto;
    padding: 0 1rem;
}

/* Card width constraints */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1rem;
}

.card {
    min-width: 250px;               /* Minimum card width */
    max-width: 400px;               /* Maximum card width */
}

/* Form field constraints */
.form-field {
    width: 100%;
    min-width: 200px;               /* Minimum usable width */
    max-width: 500px;               /* Maximum for readability */
}

/* CSS custom properties for constraints */
:root {
    --min-width-xs: 16rem;          /* 256px */
    --min-width-sm: 20rem;          /* 320px */
    --min-width-md: 24rem;          /* 384px */
    --min-width-lg: 28rem;          /* 448px */
    --max-width-xs: 20rem;          /* 320px */
    --max-width-sm: 24rem;          /* 384px */
    --max-width-md: 28rem;          /* 448px */
    --max-width-lg: 32rem;          /* 512px */
    --max-width-xl: 36rem;          /* 576px */
    --max-width-2xl: 42rem;         /* 672px */
    --max-width-3xl: 48rem;         /* 768px */
    --max-width-4xl: 56rem;         /* 896px */
    --max-width-5xl: 64rem;         /* 1024px */
    --max-width-6xl: 72rem;         /* 1152px */
    --max-width-7xl: 80rem;         /* 1280px */
    --max-width-full: 100%;
    --max-width-screen: 100vw;
}

/* Semantic constraint classes */
.container-sm { max-width: var(--max-width-2xl); }
.container-md { max-width: var(--max-width-4xl); }
.container-lg { max-width: var(--max-width-6xl); }
.container-xl { max-width: var(--max-width-7xl); }
```

### **2. Min-Height and Max-Height**

```css
/* Basic min/max height constraints */
.section {
    min-height: 400px;              /* Minimum section height */
    max-height: 800px;              /* Maximum section height */
    overflow-y: auto;               /* Scroll if content exceeds max */
}

/* Hero section constraints */
.hero-section {
    min-height: 60vh;               /* Minimum viewport proportion */
    max-height: 100vh;              /* Don't exceed full viewport */
    display: flex;
    align-items: center;
    justify-content: center;
}

/* Card constraints */
.card-container {
    min-height: 200px;              /* Minimum for content */
    max-height: 500px;              /* Prevent overly tall cards */
    overflow-y: auto;               /* Scroll for overflow */
}

/* Modal and dialog constraints */
.modal-content {
    width: 90vw;
    max-width: 600px;
    min-height: 200px;              /* Minimum usable height */
    max-height: 90vh;               /* Don't exceed viewport */
    overflow-y: auto;               /* Scroll for long content */
}

/* Sidebar constraints */
.sidebar {
    min-height: 100vh;              /* At least full viewport */
    max-height: none;               /* Allow growing with content */
}

/* Content area with constraints */
.content-wrapper {
    min-height: calc(100vh - 120px); /* Full height minus header/footer */
    max-height: none;               /* Allow natural growth */
}

/* Scrollable list constraints */
.scrollable-list {
    min-height: 200px;              /* Show at least some items */
    max-height: 400px;              /* Limit height for usability */
    overflow-y: auto;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
}

/* Textarea constraints */
.textarea-field {
    min-height: 100px;              /* Minimum for text entry */
    max-height: 300px;              /* Prevent excessive height */
    resize: vertical;               /* Allow vertical resizing */
    overflow-y: auto;
}

/* CSS Grid with height constraints */
.grid-layout {
    display: grid;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;              /* Minimum full viewport */
    max-height: 100vh;              /* Lock to viewport height */
}

.grid-content {
    overflow-y: auto;               /* Scroll the content area */
}
```

### **3. Combining Constraints**

```css
/* Comprehensive constraint examples */
.flexible-container {
    width: clamp(300px, 90vw, 1200px);
    min-height: 400px;
    max-height: 80vh;
    overflow: auto;
}

.responsive-card {
    width: 100%;
    min-width: 250px;
    max-width: 400px;
    min-height: 200px;
    max-height: 600px;
    overflow: hidden;
}

.adaptive-sidebar {
    width: clamp(200px, 25vw, 300px);
    min-height: 100vh;
    max-height: none;
    overflow-y: auto;
}

.constrained-form {
    width: 100%;
    min-width: 300px;
    max-width: 500px;
    min-height: 400px;
    max-height: 80vh;
    overflow-y: auto;
    margin: 0 auto;
}

/* Media query specific constraints */
.responsive-constraints {
    width: 100%;
    min-width: 250px;
    max-width: none;
}

@media (min-width: 768px) {
    .responsive-constraints {
        max-width: 600px;
        margin: 0 auto;
    }
}

@media (min-width: 1024px) {
    .responsive-constraints {
        max-width: 800px;
    }
}
```

---

## 🔲 **Aspect Ratio**

Modern CSS property for maintaining proportional relationships:

### **1. Basic Aspect Ratio**

```css
/* Basic aspect ratio syntax */
.aspect-ratio-basic {
    aspect-ratio: 16/9;             /* 16:9 widescreen ratio */
    width: 100%;
    background-color: #f3f4f6;
}

.aspect-ratio-square {
    aspect-ratio: 1;                /* 1:1 square ratio */
    width: 300px;
}

.aspect-ratio-portrait {
    aspect-ratio: 3/4;              /* 3:4 portrait ratio */
    width: 100%;
    max-width: 300px;
}

/* Common aspect ratios */
.ratio-16-9 { aspect-ratio: 16/9; }    /* Widescreen video */
.ratio-4-3 { aspect-ratio: 4/3; }      /* Traditional TV */
.ratio-3-2 { aspect-ratio: 3/2; }      /* Classic photography */
.ratio-21-9 { aspect-ratio: 21/9; }    /* Ultra-wide */
.ratio-1-1 { aspect-ratio: 1/1; }      /* Square */
.ratio-9-16 { aspect-ratio: 9/16; }    /* Mobile/vertical video */

/* CSS custom properties for ratios */
:root {
    --aspect-square: 1;
    --aspect-video: 16/9;
    --aspect-photo: 4/3;
    --aspect-portrait: 3/4;
    --aspect-ultrawide: 21/9;
    --aspect-golden: 1.618/1;       /* Golden ratio */
}

.dynamic-aspect {
    aspect-ratio: var(--aspect-video);
    width: 100%;
}
```

### **2. Responsive Aspect Ratios**

```css
/* Responsive aspect ratio changes */
.responsive-aspect {
    aspect-ratio: 1;                /* Square on mobile */
    width: 100%;
}

@media (min-width: 768px) {
    .responsive-aspect {
        aspect-ratio: 4/3;          /* 4:3 on tablet */
    }
}

@media (min-width: 1024px) {
    .responsive-aspect {
        aspect-ratio: 16/9;         /* 16:9 on desktop */
    }
}

/* Container query aspect ratios */
@container (min-width: 400px) {
    .container-aspect {
        aspect-ratio: 16/9;
    }
}

@container (max-width: 399px) {
    .container-aspect {
        aspect-ratio: 1;
    }
}

/* Fluid aspect ratio with clamp */
.fluid-aspect {
    aspect-ratio: 16/9;
    width: clamp(200px, 50vw, 600px);
}

/* Breakpoint-specific aspect ratios */
.hero-image {
    aspect-ratio: 2/1;              /* Wide banner on mobile */
    width: 100%;
}

@media (min-width: 768px) {
    .hero-image {
        aspect-ratio: 3/1;          /* Even wider on desktop */
    }
}
```

### **3. Practical Aspect Ratio Applications**

```css
/* Video containers */
.video-container {
    aspect-ratio: 16/9;
    width: 100%;
    background-color: #000;
    border-radius: 8px;
    overflow: hidden;
}

.video-container iframe,
.video-container video {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Image galleries */
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 1rem;
}

.gallery-item {
    aspect-ratio: 1;
    overflow: hidden;
    border-radius: 8px;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
}

.gallery-item:hover img {
    transform: scale(1.05);
}

/* Card layouts with consistent proportions */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
}

.card {
    aspect-ratio: 3/4;              /* Portrait card ratio */
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    overflow: hidden;
    background: white;
    display: flex;
    flex-direction: column;
}

.card-image {
    aspect-ratio: 16/9;
    overflow: hidden;
}

.card-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.card-content {
    flex: 1;
    padding: 1rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

/* Avatar and profile images */
.avatar {
    aspect-ratio: 1;
    width: 80px;
    border-radius: 50%;
    overflow: hidden;
    border: 3px solid white;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.avatar-large {
    width: 120px;
}

.avatar-small {
    width: 40px;
}

/* Product showcase */
.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
}

.product-card {
    aspect-ratio: 3/4;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s ease;
}

.product-card:hover {
    transform: translateY(-2px);
}

.product-image {
    aspect-ratio: 1;
    overflow: hidden;
}

.product-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.product-info {
    flex: 1;
    padding: 1rem;
    background: white;
}

/* Logo containers */
.logo-container {
    aspect-ratio: 3/1;              /* Wide logo format */
    width: 200px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: white;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
}

.logo-square {
    aspect-ratio: 1;
    width: 60px;
}

/* Banner and hero sections */
.hero-banner {
    aspect-ratio: 5/2;              /* Wide banner proportion */
    width: 100%;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    text-align: center;
}

@media (max-width: 768px) {
    .hero-banner {
        aspect-ratio: 3/2;          /* Taller on mobile */
    }
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Responsive Layout System**

```html
<div class="layout-system">
    <header class="header">
        <div class="container">
            <div class="logo">Brand</div>
            <nav class="navigation">
                <a href="#" class="nav-link">Home</a>
                <a href="#" class="nav-link">About</a>
                <a href="#" class="nav-link">Services</a>
                <a href="#" class="nav-link">Contact</a>
            </nav>
        </div>
    </header>

    <main class="main">
        <section class="hero">
            <div class="container">
                <div class="hero-content">
                    <h1 class="hero-title">Responsive Web Design</h1>
                    <p class="hero-description">Creating layouts that work on all devices</p>
                    <button class="hero-button">Get Started</button>
                </div>
            </div>
        </section>

        <section class="features">
            <div class="container">
                <div class="features-grid">
                    <div class="feature-card">
                        <div class="feature-icon"></div>
                        <h3 class="feature-title">Responsive</h3>
                        <p class="feature-description">Works on all screen sizes</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"></div>
                        <h3 class="feature-title">Fast</h3>
                        <p class="feature-description">Optimized for performance</p>
                    </div>
                    <div class="feature-card">
                        <div class="feature-icon"></div>
                        <h3 class="feature-title">Modern</h3>
                        <p class="feature-description">Built with latest standards</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="footer">
        <div class="container">
            <p class="footer-text">© 2024 Your Company. All rights reserved.</p>
        </div>
    </footer>
</div>
```

```css
/* Responsive layout system with width & height control */
:root {
    /* Spacing scale */
    --space-xs: 0.5rem;
    --space-sm: 1rem;
    --space-md: 1.5rem;
    --space-lg: 2rem;
    --space-xl: 3rem;
    --space-2xl: 4rem;

    /* Container widths */
    --container-sm: 640px;
    --container-md: 768px;
    --container-lg: 1024px;
    --container-xl: 1280px;

    /* Component heights */
    --header-height: 80px;
    --footer-height: 60px;
    --hero-height-mobile: 60vh;
    --hero-height-desktop: 80vh;
}

/* Global box-sizing reset */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* Layout system container */
.layout-system {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

/* Container component */
.container {
    width: 100%;
    max-width: var(--container-xl);
    margin: 0 auto;
    padding: 0 var(--space-sm);
}

@media (min-width: 768px) {
    .container {
        padding: 0 var(--space-md);
    }
}

@media (min-width: 1024px) {
    .container {
        padding: 0 var(--space-lg);
    }
}

/* Header */
.header {
    height: var(--header-height);
    background: white;
    border-bottom: 1px solid #e5e7eb;
    position: sticky;
    top: 0;
    z-index: 50;
}

.header .container {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: #1f2937;
}

.navigation {
    display: flex;
    gap: var(--space-md);
}

.nav-link {
    padding: var(--space-xs) var(--space-sm);
    color: #6b7280;
    text-decoration: none;
    font-weight: 500;
    transition: color 0.2s ease;
}

.nav-link:hover {
    color: #3b82f6;
}

/* Main content area */
.main {
    flex: 1;
}

/* Hero section */
.hero {
    min-height: var(--hero-height-mobile);
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    display: flex;
    align-items: center;
    color: white;
}

@media (min-width: 768px) {
    .hero {
        min-height: var(--hero-height-desktop);
    }
}

.hero-content {
    text-align: center;
    max-width: 600px;
    margin: 0 auto;
}

.hero-title {
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 700;
    margin: 0 0 var(--space-md) 0;
    line-height: 1.2;
}

.hero-description {
    font-size: clamp(1rem, 2vw, 1.25rem);
    margin: 0 0 var(--space-xl) 0;
    opacity: 0.9;
}

.hero-button {
    padding: var(--space-md) var(--space-xl);
    background: white;
    color: #667eea;
    border: none;
    border-radius: 8px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.2s ease;
}

.hero-button:hover {
    transform: translateY(-2px);
}

/* Features section */
.features {
    padding: var(--space-2xl) 0;
    background: #f9fafb;
}

.features-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: var(--space-xl);
    max-width: 800px;
    margin: 0 auto;
}

@media (min-width: 768px) {
    .features-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: var(--space-lg);
    }
}

.feature-card {
    text-align: center;
    padding: var(--space-lg);
    background: white;
    border-radius: 12px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.feature-icon {
    width: 60px;
    height: 60px;
    aspect-ratio: 1;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border-radius: 12px;
    margin: 0 auto var(--space-md) auto;
}

.feature-title {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0 0 var(--space-sm) 0;
    color: #1f2937;
}

.feature-description {
    color: #6b7280;
    margin: 0;
    line-height: 1.6;
}

/* Footer */
.footer {
    height: var(--footer-height);
    background: #1f2937;
    color: white;
    display: flex;
    align-items: center;
}

.footer-text {
    margin: 0;
    text-align: center;
    width: 100%;
    font-size: 0.875rem;
    color: #9ca3af;
}

/* Responsive adjustments */
@media (max-width: 767px) {
    .navigation {
        display: none; /* Simplified for demo */
    }

    .feature-card {
        padding: var(--space-md);
    }

    .hero-content {
        padding: var(--space-md);
    }
}
```

### **Example 2: Card Grid with Aspect Ratios**

```html
<div class="gallery">
    <div class="gallery-header">
        <h2 class="gallery-title">Image Gallery</h2>
        <p class="gallery-subtitle">A responsive grid with consistent aspect ratios</p>
    </div>

    <div class="gallery-grid">
        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=1" alt="Gallery image 1">
            </div>
            <div class="item-content">
                <h3 class="item-title">Mountain Landscape</h3>
                <p class="item-description">Beautiful mountain scenery captured at sunrise</p>
                <div class="item-meta">
                    <span class="item-date">Jan 15, 2024</span>
                    <span class="item-views">1.2k views</span>
                </div>
            </div>
        </div>

        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=2" alt="Gallery image 2">
            </div>
            <div class="item-content">
                <h3 class="item-title">Ocean Waves</h3>
                <p class="item-description">Powerful waves crashing against rocky coastline</p>
                <div class="item-meta">
                    <span class="item-date">Jan 12, 2024</span>
                    <span class="item-views">890 views</span>
                </div>
            </div>
        </div>

        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=3" alt="Gallery image 3">
            </div>
            <div class="item-content">
                <h3 class="item-title">Forest Path</h3>
                <p class="item-description">Peaceful walking trail through dense woodland</p>
                <div class="item-meta">
                    <span class="item-date">Jan 10, 2024</span>
                    <span class="item-views">2.1k views</span>
                </div>
            </div>
        </div>

        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=4" alt="Gallery image 4">
            </div>
            <div class="item-content">
                <h3 class="item-title">City Skyline</h3>
                <p class="item-description">Modern urban architecture at golden hour</p>
                <div class="item-meta">
                    <span class="item-date">Jan 8, 2024</span>
                    <span class="item-views">3.5k views</span>
                </div>
            </div>
        </div>

        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=5" alt="Gallery image 5">
            </div>
            <div class="item-content">
                <h3 class="item-title">Desert Dunes</h3>
                <p class="item-description">Sand formations shaped by wind and time</p>
                <div class="item-meta">
                    <span class="item-date">Jan 5, 2024</span>
                    <span class="item-views">1.8k views</span>
                </div>
            </div>
        </div>

        <div class="gallery-item">
            <div class="item-image">
                <img src="https://picsum.photos/400/400?random=6" alt="Gallery image 6">
            </div>
            <div class="item-content">
                <h3 class="item-title">Aurora Borealis</h3>
                <p class="item-description">Northern lights dancing across the night sky</p>
                <div class="item-meta">
                    <span class="item-date">Jan 3, 2024</span>
                    <span class="item-views">4.2k views</span>
                </div>
            </div>
        </div>
    </div>
</div>
```

```css
/* Gallery with consistent aspect ratios */
:root {
    --gallery-gap: 1.5rem;
    --card-min-width: 280px;
    --card-max-width: 400px;
    --image-aspect: 1;              /* Square images */
    --border-radius: 12px;
    --transition-duration: 0.3s;
}

.gallery {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem 1rem;
}

/* Gallery header */
.gallery-header {
    text-align: center;
    margin-bottom: 3rem;
}

.gallery-title {
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 700;
    margin: 0 0 1rem 0;
    color: #1f2937;
}

.gallery-subtitle {
    font-size: 1.125rem;
    color: #6b7280;
    margin: 0;
    max-width: 600px;
    margin: 0 auto;
}

/* Gallery grid */
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(var(--card-min-width), 1fr));
    gap: var(--gallery-gap);
    margin-top: 2rem;
}

/* Gallery items */
.gallery-item {
    background: white;
    border-radius: var(--border-radius);
    overflow: hidden;
    box-shadow:
        0 1px 3px rgba(0, 0, 0, 0.1),
        0 1px 2px rgba(0, 0, 0, 0.06);
    transition: all var(--transition-duration) ease;
    display: flex;
    flex-direction: column;
    max-width: var(--card-max-width);
    margin: 0 auto;
    width: 100%;
}

.gallery-item:hover {
    transform: translateY(-4px);
    box-shadow:
        0 4px 6px rgba(0, 0, 0, 0.1),
        0 2px 4px rgba(0, 0, 0, 0.06);
}

/* Image container */
.item-image {
    aspect-ratio: var(--image-aspect);
    overflow: hidden;
    background-color: #f3f4f6;
    position: relative;
}

.item-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform var(--transition-duration) ease;
}

.gallery-item:hover .item-image img {
    transform: scale(1.05);
}

/* Content area */
.item-content {
    flex: 1;
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
}

.item-title {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0 0 0.5rem 0;
    color: #1f2937;
    line-height: 1.3;
}

.item-description {
    flex: 1;
    font-size: 0.875rem;
    color: #6b7280;
    line-height: 1.5;
    margin: 0 0 1rem 0;
}

/* Meta information */
.item-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.75rem;
    color: #9ca3af;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-weight: 500;
}

.item-date,
.item-views {
    padding: 0.25rem 0;
}

/* Responsive adjustments */
@media (max-width: 640px) {
    :root {
        --gallery-gap: 1rem;
        --card-min-width: 250px;
    }

    .gallery {
        padding: 1.5rem 1rem;
    }

    .gallery-header {
        margin-bottom: 2rem;
    }

    .item-content {
        padding: 1rem;
    }

    .item-meta {
        flex-direction: column;
        align-items: flex-start;
        gap: 0.25rem;
    }
}

@media (min-width: 768px) {
    .gallery-grid {
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    }
}

@media (min-width: 1024px) {
    .gallery-grid {
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    }
}

/* Alternative aspect ratios for variety */
.gallery-item:nth-child(3n) .item-image {
    aspect-ratio: 4/3;              /* Landscape for every 3rd item */
}

.gallery-item:nth-child(5n) .item-image {
    aspect-ratio: 3/4;              /* Portrait for every 5th item */
}

/* Loading state */
.item-image::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(
        90deg,
        transparent,
        rgba(255, 255, 255, 0.4),
        transparent
    );
    transform: translateX(-100%);
    animation: loading 1.5s infinite;
}

@keyframes loading {
    100% {
        transform: translateX(100%);
    }
}

/* Focus states for accessibility */
.gallery-item {
    transition: all var(--transition-duration) ease;
}

.gallery-item:focus-within {
    outline: 2px solid #3b82f6;
    outline-offset: 2px;
}

/* Print styles */
@media print {
    .gallery-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 1rem;
    }

    .gallery-item {
        break-inside: avoid;
        box-shadow: none;
        border: 1px solid #e5e7eb;
    }

    .item-image {
        aspect-ratio: 3/2;
    }
}
```

---

## 🏁 **Summary**

CSS Width & Height properties provide complete control over element dimensions, enabling precise layouts and responsive designs. Key takeaways:

### **Fundamental Properties**
- **width** - Controls horizontal element dimensions with various units
- **height** - Controls vertical element dimensions with special considerations
- **box-sizing** - Determines how dimensions are calculated (border-box recommended)
- **min/max constraints** - Set boundaries for responsive flexibility
- **aspect-ratio** - Maintains proportional relationships between dimensions

### **Units and Values**
- **Absolute Units** - px, pt, cm, in for fixed dimensions
- **Relative Units** - %, em, rem for scalable dimensions
- **Viewport Units** - vw, vh, vi, vb for viewport-relative sizing
- **Intrinsic Keywords** - auto, max-content, min-content, fit-content for content-based sizing
- **Modern Functions** - clamp(), calc(), min(), max() for dynamic calculations

### **Responsive Techniques**
- **Mobile-First** - Start with mobile dimensions and scale up
- **Fluid Sizing** - Use clamp() for smooth scaling across breakpoints
- **Container Queries** - Size elements based on container dimensions
- **Flexible Grids** - Combine CSS Grid with min/max functions for adaptive layouts
- **Content Constraints** - Use ch units and max-width for optimal reading experiences

### **Best Practices**
- **Box-Sizing** - Use border-box for predictable sizing behavior
- **Constraints** - Always set min/max values for responsive safety
- **Performance** - Avoid layout shifts with consistent aspect ratios
- **Accessibility** - Ensure minimum touch targets and readable text sizes
- **Content First** - Size containers to fit content, not arbitrary dimensions
- **Progressive Enhancement** - Provide fallbacks for modern features

### **Modern Features**
- **Aspect Ratio** - CSS aspect-ratio property for proportional layouts
- **Logical Properties** - inline-size and block-size for international layouts
- **Dynamic Viewport Units** - dvh, svh, lvh for mobile-aware sizing
- **Container Queries** - Size elements based on container context
- **CSS Functions** - Advanced calculations with clamp(), min(), max()

### **Layout Patterns**
- **Full-Height Apps** - Use 100vh with flex for proper layout structure
- **Card Grids** - Combine CSS Grid with aspect ratios for consistent layouts
- **Responsive Images** - Use aspect-ratio with object-fit for perfect image display
- **Sidebar Layouts** - Fixed/flexible width combinations for app interfaces
- **Content Areas** - Optimal reading widths with max-width constraints

### **Common Pitfalls**
- **Percentage Heights** - Require parent elements with defined heights
- **Viewport Overflow** - Mobile browsers with dynamic viewports
- **Content Overflow** - Missing overflow handling for constrained dimensions
- **Box Model Confusion** - Not understanding content-box vs border-box
- **Rigid Layouts** - Not providing enough flexibility for different content

### **Next Steps**
- Practice creating flexible, responsive dimension systems
- Master CSS Grid and Flexbox for layout control
- Learn container queries for component-based responsive design
- Study aspect ratio applications for multimedia content
- Explore CSS functions for dynamic dimension calculations
- Develop mobile-first responsive design strategies

---

**[← Previous: Fonts](../08-Fonts/README.md)** | **[Next: Margin & Padding →](../10-Margin-Padding/README.md)**

---

*Master dimensions, master layout! 📐*