# 🔄 CSS Border Radius - Creating Smooth, Modern Corners

## 📋 **Learning Overview**
Border radius is a powerful CSS property that allows you to create rounded corners on elements, transforming sharp, rectangular shapes into smooth, modern designs. This property is fundamental to contemporary web design, enabling everything from subtle corner rounding to perfect circles and complex curved shapes. Understanding border radius opens up countless design possibilities for creating polished, professional interfaces.

### **Why Border Radius Matters**
- **Modern Aesthetics** - Softens harsh rectangular designs for contemporary appeal
- **Visual Hierarchy** - Creates distinction between different interface elements
- **Brand Expression** - Enables consistent design language across components
- **User Experience** - Provides visual cues and improves interface affordability
- **Design Trends** - Essential for current design trends and frameworks
- **Creative Freedom** - Enables complex shapes and artistic design elements

---

## 🎯 **Learning Objectives**

By the end of this lesson, you will:
- **Master Border Radius Syntax** - Use all border-radius properties effectively
- **Create Custom Shapes** - Design circles, pills, and complex curved elements
- **Apply Consistent Rounding** - Implement systematic border radius patterns
- **Build Modern Components** - Create cards, buttons, and interface elements
- **Understand Corner Control** - Control individual corners independently
- **Optimize for Responsive Design** - Scale border radius appropriately across devices

---

## 🎨 **Basic Border Radius**

Border radius creates rounded corners by defining the radius of the corner's curve:

### **1. Basic Syntax and Values**

```css
/* Basic border radius */
.basic-radius {
    border-radius: 8px;             /* All corners: 8px radius */
    border-radius: 1rem;            /* All corners: 1rem radius */
    border-radius: 50%;             /* All corners: 50% of element size */
    border-radius: 0;               /* No rounding (sharp corners) */
}

/* Units for border radius */
.radius-units {
    border-radius: 10px;            /* Pixels - most common */
    border-radius: 1rem;            /* Root em units */
    border-radius: 0.5em;           /* Em units (relative to font size) */
    border-radius: 25%;             /* Percentage of element dimensions */
    border-radius: 2vw;             /* Viewport width units */
    border-radius: 1vh;             /* Viewport height units */
}

/* CSS custom properties for consistent radius */
:root {
    --radius-none: 0;
    --radius-sm: 0.125rem;          /* 2px */
    --radius-md: 0.25rem;           /* 4px */
    --radius-lg: 0.375rem;          /* 6px */
    --radius-xl: 0.5rem;            /* 8px */
    --radius-2xl: 0.75rem;          /* 12px */
    --radius-3xl: 1rem;             /* 16px */
    --radius-4xl: 1.5rem;           /* 24px */
    --radius-full: 9999px;          /* Fully rounded (pill shape) */
    --radius-circle: 50%;           /* Perfect circle */
}

/* Semantic radius classes */
.rounded-none { border-radius: var(--radius-none); }
.rounded-sm { border-radius: var(--radius-sm); }
.rounded { border-radius: var(--radius-md); }
.rounded-md { border-radius: var(--radius-lg); }
.rounded-lg { border-radius: var(--radius-xl); }
.rounded-xl { border-radius: var(--radius-2xl); }
.rounded-2xl { border-radius: var(--radius-3xl); }
.rounded-3xl { border-radius: var(--radius-4xl); }
.rounded-full { border-radius: var(--radius-full); }
.rounded-circle { border-radius: var(--radius-circle); }
```

### **2. Multiple Values Syntax**

```css
/* Two values: horizontal / vertical */
.elliptical-corners {
    border-radius: 20px / 10px;     /* Horizontal: 20px, Vertical: 10px */
    border-radius: 2rem / 1rem;     /* Creates elliptical corners */
    border-radius: 50% / 25%;       /* Elliptical shape */
}

/* Four values: top-left, top-right, bottom-right, bottom-left */
.individual-corners {
    border-radius: 10px 20px 30px 40px;
    /* top-left: 10px, top-right: 20px, bottom-right: 30px, bottom-left: 40px */
}

/* Three values: top-left, top-right & bottom-left, bottom-right */
.three-values {
    border-radius: 10px 20px 30px;
    /* top-left: 10px, top-right & bottom-left: 20px, bottom-right: 30px */
}

/* Two values: top-left & bottom-right, top-right & bottom-left */
.diagonal-corners {
    border-radius: 20px 5px;
    /* top-left & bottom-right: 20px, top-right & bottom-left: 5px */
}

/* Complex elliptical syntax */
.complex-elliptical {
    border-radius: 10px 20px 30px 40px / 5px 10px 15px 20px;
    /* Each corner has different horizontal and vertical radii */
}

/* Practical examples */
.asymmetric-card {
    border-radius: 20px 20px 5px 5px; /* Rounded top, sharp bottom */
}

.speech-bubble {
    border-radius: 20px 20px 20px 5px; /* One pointed corner */
}

.organic-shape {
    border-radius: 30px 10px 40px 15px; /* Irregular organic feel */
}
```

### **3. Individual Corner Properties**

```css
/* Individual corner control */
.individual-corner-control {
    border-top-left-radius: 20px;
    border-top-right-radius: 10px;
    border-bottom-right-radius: 5px;
    border-bottom-left-radius: 15px;
}

/* Elliptical individual corners */
.elliptical-individual {
    border-top-left-radius: 20px 10px;     /* Horizontal: 20px, Vertical: 10px */
    border-top-right-radius: 15px 5px;
    border-bottom-right-radius: 25px 15px;
    border-bottom-left-radius: 10px 20px;
}

/* Practical individual corner examples */
.notification-badge {
    border-top-left-radius: 4px;
    border-top-right-radius: 4px;
    border-bottom-right-radius: 4px;
    border-bottom-left-radius: 0;          /* Sharp corner for pointing */
}

.tab-button {
    border-top-left-radius: 8px;
    border-top-right-radius: 8px;
    border-bottom-left-radius: 0;
    border-bottom-right-radius: 0;
}

.dropdown-menu {
    border-top-left-radius: 0;
    border-top-right-radius: 8px;          /* Aligns with dropdown trigger */
    border-bottom-right-radius: 8px;
    border-bottom-left-radius: 8px;
}

/* Using CSS custom properties for individual corners */
:root {
    --corner-tl: var(--radius-lg);
    --corner-tr: var(--radius-lg);
    --corner-br: var(--radius-lg);
    --corner-bl: var(--radius-lg);
}

.custom-corners {
    border-top-left-radius: var(--corner-tl);
    border-top-right-radius: var(--corner-tr);
    border-bottom-right-radius: var(--corner-br);
    border-bottom-left-radius: var(--corner-bl);
}
```

---

## 🔲 **Common Shapes and Patterns**

### **1. Geometric Shapes**

```css
/* Perfect circle */
.circle {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background-color: #3b82f6;
}

/* Responsive circle */
.responsive-circle {
    aspect-ratio: 1;                /* Maintains square proportions */
    border-radius: 50%;
    background-color: #10b981;
}

/* Pill shape (rounded rectangle) */
.pill {
    padding: 0.5rem 1rem;
    border-radius: 9999px;          /* Large enough to round ends completely */
    background-color: #f59e0b;
    color: white;
    display: inline-block;
}

/* Stadium shape */
.stadium {
    width: 200px;
    height: 100px;
    border-radius: 50px;            /* Half the height for perfect ends */
    background-color: #8b5cf6;
}

/* Rounded square */
.rounded-square {
    width: 120px;
    height: 120px;
    border-radius: 20px;            /* Subtle rounding */
    background-color: #ef4444;
}

/* Squircle (square + circle) */
.squircle {
    width: 120px;
    height: 120px;
    border-radius: 30px;            /* 25% of width/height */
    background-color: #06b6d4;
}

/* Ellipse */
.ellipse {
    width: 200px;
    height: 100px;
    border-radius: 50%;             /* Creates ellipse with different dimensions */
    background-color: #84cc16;
}

/* Semicircle */
.semicircle {
    width: 100px;
    height: 50px;
    border-radius: 50px 50px 0 0;   /* Rounded top, flat bottom */
    background-color: #f97316;
}

/* Quarter circle */
.quarter-circle {
    width: 100px;
    height: 100px;
    border-radius: 0 0 100px 0;     /* One rounded corner */
    background-color: #ec4899;
}
```

### **2. Interface Elements**

```css
/* Button styles */
.button-subtle {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-lg);
    background-color: #3b82f6;
    color: white;
    border: none;
    cursor: pointer;
    transition: all 0.2s ease;
}

.button-rounded {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-2xl);
    background-color: #10b981;
    color: white;
    border: none;
    cursor: pointer;
}

.button-pill {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-full);
    background-color: #8b5cf6;
    color: white;
    border: none;
    cursor: pointer;
}

.button-sharp {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-none);
    background-color: #ef4444;
    color: white;
    border: none;
    cursor: pointer;
}

/* Card variations */
.card-subtle {
    padding: 1.5rem;
    border-radius: var(--radius-lg);
    background: white;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.card-rounded {
    padding: 1.5rem;
    border-radius: var(--radius-2xl);
    background: white;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.card-extra-rounded {
    padding: 1.5rem;
    border-radius: var(--radius-3xl);
    background: white;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

/* Input field styles */
.input-subtle {
    padding: 0.75rem 1rem;
    border: 2px solid #d1d5db;
    border-radius: var(--radius-md);
    font-size: 1rem;
    transition: border-color 0.2s ease;
}

.input-rounded {
    padding: 0.75rem 1rem;
    border: 2px solid #d1d5db;
    border-radius: var(--radius-xl);
    font-size: 1rem;
}

.input-pill {
    padding: 0.75rem 1rem;
    border: 2px solid #d1d5db;
    border-radius: var(--radius-full);
    font-size: 1rem;
}

/* Badge and tag styles */
.badge {
    padding: 0.25rem 0.75rem;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
}

.badge-rounded {
    border-radius: var(--radius-md);
    background-color: #dbeafe;
    color: #1e40af;
}

.badge-pill {
    border-radius: var(--radius-full);
    background-color: #dcfce7;
    color: #166534;
}

/* Avatar styles */
.avatar {
    width: 60px;
    height: 60px;
    overflow: hidden;
    border: 3px solid white;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.avatar-rounded {
    border-radius: var(--radius-xl);
}

.avatar-circle {
    border-radius: var(--radius-circle);
}

.avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### **3. Creative and Complex Shapes**

```css
/* Organic shapes */
.organic-blob {
    width: 200px;
    height: 150px;
    border-radius: 60px 40px 80px 30px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.irregular-shape {
    width: 180px;
    height: 120px;
    border-radius: 40px 15px 60px 25px / 30px 50px 20px 40px;
    background: linear-gradient(45deg, #f093fb 0%, #f5576c 100%);
}

/* Speech bubbles */
.speech-bubble {
    position: relative;
    padding: 1rem 1.5rem;
    background-color: #3b82f6;
    color: white;
    border-radius: 18px 18px 18px 3px;
    max-width: 300px;
}

.speech-bubble::after {
    content: '';
    position: absolute;
    bottom: -8px;
    left: 20px;
    width: 0;
    height: 0;
    border-left: 8px solid transparent;
    border-right: 8px solid transparent;
    border-top: 8px solid #3b82f6;
}

/* Ticket shape */
.ticket {
    position: relative;
    padding: 1rem 1.5rem;
    background-color: #f8fafc;
    border: 2px dashed #cbd5e1;
    border-radius: 12px;
}

.ticket::before,
.ticket::after {
    content: '';
    position: absolute;
    top: 50%;
    width: 20px;
    height: 20px;
    background-color: white;
    border-radius: 50%;
    transform: translateY(-50%);
}

.ticket::before {
    left: -10px;
}

.ticket::after {
    right: -10px;
}

/* Leaf shape */
.leaf-shape {
    width: 80px;
    height: 120px;
    background-color: #22c55e;
    border-radius: 0 100% 0 100%;
    transform: rotate(45deg);
}

/* Heart shape (using border-radius) */
.heart {
    position: relative;
    width: 100px;
    height: 80px;
    transform: rotate(-45deg);
}

.heart::before,
.heart::after {
    content: '';
    position: absolute;
    left: 50px;
    top: 0;
    width: 50px;
    height: 80px;
    background: #ef4444;
    border-radius: 50px 50px 0 0;
    transform: rotate(-45deg);
    transform-origin: 0 100%;
}

.heart::after {
    left: 0;
    transform: rotate(45deg);
    transform-origin: 100% 100%;
}

/* Infinity symbol */
.infinity {
    width: 150px;
    height: 75px;
    border-radius: 75px 75px 0 0;
    border: 10px solid #8b5cf6;
    border-bottom: none;
    transform: rotate(45deg);
}

.infinity::before {
    content: '';
    position: absolute;
    top: -10px;
    left: -10px;
    width: 150px;
    height: 75px;
    border-radius: 0 0 75px 75px;
    border: 10px solid #8b5cf6;
    border-top: none;
    transform: rotate(90deg);
}
```

---

## 📱 **Responsive Border Radius**

### **1. Adaptive Radius Systems**

```css
/* Responsive radius scale */
:root {
    /* Mobile radius (base) */
    --radius-responsive-sm: 4px;
    --radius-responsive-md: 6px;
    --radius-responsive-lg: 8px;
    --radius-responsive-xl: 12px;
}

@media (min-width: 768px) {
    :root {
        /* Tablet radius */
        --radius-responsive-sm: 6px;
        --radius-responsive-md: 8px;
        --radius-responsive-lg: 12px;
        --radius-responsive-xl: 16px;
    }
}

@media (min-width: 1024px) {
    :root {
        /* Desktop radius */
        --radius-responsive-sm: 8px;
        --radius-responsive-md: 12px;
        --radius-responsive-lg: 16px;
        --radius-responsive-xl: 20px;
    }
}

/* Responsive components */
.responsive-card {
    padding: 1rem;
    border-radius: var(--radius-responsive-md);
    background: white;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.responsive-button {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-responsive-lg);
    background-color: #3b82f6;
    color: white;
    border: none;
    cursor: pointer;
}

/* Fluid border radius with clamp() */
.fluid-radius {
    border-radius: clamp(8px, 2vw, 20px);
    /* Min: 8px, Preferred: 2vw, Max: 20px */
}

.hero-section {
    border-radius: clamp(12px, 3vw, 32px);
    /* Scales smoothly with viewport */
}

/* Container query responsive radius */
@container (min-width: 400px) {
    .container-radius {
        border-radius: 12px;
    }
}

@container (min-width: 600px) {
    .container-radius {
        border-radius: 16px;
    }
}

/* Device-specific radius adjustments */
@media (max-width: 640px) {
    .mobile-subtle {
        border-radius: 6px;          /* Smaller radius on mobile */
    }
}

@media (min-width: 1440px) {
    .desktop-enhanced {
        border-radius: 24px;         /* Larger radius on large screens */
    }
}
```

### **2. Content-Aware Radius**

```css
/* Image container radius */
.image-container {
    border-radius: var(--radius-lg);
    overflow: hidden;               /* Ensures image respects border radius */
}

.image-container img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;                 /* Removes default image spacing */
}

/* Video container radius */
.video-container {
    border-radius: var(--radius-xl);
    overflow: hidden;
    aspect-ratio: 16/9;
}

.video-container video,
.video-container iframe {
    width: 100%;
    height: 100%;
    border-radius: inherit;         /* Inherit parent radius */
}

/* Text content radius */
.text-container {
    padding: 1.5rem;
    border-radius: var(--radius-lg);
    background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
}

/* Icon container radius */
.icon-container {
    width: 48px;
    height: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: var(--radius-xl);
    background-color: #dbeafe;
    color: #1e40af;
}

.icon-container-circle {
    border-radius: 50%;
}

/* Progress bar radius */
.progress-container {
    width: 100%;
    height: 8px;
    background-color: #e5e7eb;
    border-radius: var(--radius-full);
    overflow: hidden;
}

.progress-bar {
    height: 100%;
    background: linear-gradient(90deg, #3b82f6 0%, #1d4ed8 100%);
    border-radius: inherit;
    transition: width 0.3s ease;
}
```

### **3. Interactive Radius States**

```css
/* Hover state radius changes */
.interactive-card {
    padding: 1.5rem;
    border-radius: var(--radius-lg);
    background: white;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
    cursor: pointer;
}

.interactive-card:hover {
    border-radius: var(--radius-xl);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
    transform: translateY(-2px);
}

/* Button radius animations */
.morphing-button {
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-lg);
    background-color: #3b82f6;
    color: white;
    border: none;
    cursor: pointer;
    transition: all 0.3s ease;
}

.morphing-button:hover {
    border-radius: var(--radius-full);
    padding: 0.75rem 2rem;
}

.morphing-button:active {
    border-radius: var(--radius-sm);
}

/* Focus state radius */
.input-morphing {
    padding: 0.75rem 1rem;
    border: 2px solid #d1d5db;
    border-radius: var(--radius-md);
    transition: all 0.2s ease;
}

.input-morphing:focus {
    border-radius: var(--radius-lg);
    border-color: #3b82f6;
    outline: none;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

/* Loading state radius animation */
.loading-element {
    width: 100px;
    height: 40px;
    background-color: #6b7280;
    border-radius: var(--radius-md);
    animation: radiusLoad 2s ease-in-out infinite;
}

@keyframes radiusLoad {
    0%, 100% {
        border-radius: var(--radius-md);
    }
    50% {
        border-radius: var(--radius-full);
    }
}

/* Pulsing radius effect */
.pulse-radius {
    width: 80px;
    height: 80px;
    background-color: #3b82f6;
    border-radius: 50%;
    animation: radiusPulse 2s ease-in-out infinite;
}

@keyframes radiusPulse {
    0%, 100% {
        border-radius: 50%;
        transform: scale(1);
    }
    50% {
        border-radius: 25%;
        transform: scale(1.1);
    }
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Modern Card Component System**

```html
<div class="card-gallery">
    <div class="card-container">
        <div class="card card-basic">
            <div class="card-header">
                <h3 class="card-title">Basic Card</h3>
            </div>
            <div class="card-body">
                <p>A simple card with subtle border radius for a clean, modern look.</p>
            </div>
            <div class="card-footer">
                <button class="button button-basic">Learn More</button>
            </div>
        </div>

        <div class="card card-rounded">
            <div class="card-image">
                <img src="https://picsum.photos/300/200?random=1" alt="Card image">
            </div>
            <div class="card-header">
                <h3 class="card-title">Rounded Card</h3>
            </div>
            <div class="card-body">
                <p>A card with more pronounced rounding for a softer, friendlier appearance.</p>
            </div>
            <div class="card-footer">
                <button class="button button-rounded">Explore</button>
            </div>
        </div>

        <div class="card card-extra-rounded">
            <div class="card-header">
                <div class="avatar-container">
                    <img src="https://picsum.photos/60/60?random=2" alt="Avatar" class="avatar">
                </div>
                <div class="card-meta">
                    <h3 class="card-title">Extra Rounded</h3>
                    <p class="card-subtitle">Premium Design</p>
                </div>
            </div>
            <div class="card-body">
                <p>A card with extra rounding for premium, luxury applications.</p>
                <div class="badge-container">
                    <span class="badge badge-primary">Featured</span>
                    <span class="badge badge-secondary">New</span>
                </div>
            </div>
            <div class="card-footer">
                <button class="button button-pill">Get Started</button>
            </div>
        </div>

        <div class="card card-asymmetric">
            <div class="card-header">
                <h3 class="card-title">Asymmetric Card</h3>
            </div>
            <div class="card-body">
                <p>A creative card with asymmetric border radius for unique, artistic designs.</p>
            </div>
            <div class="card-footer">
                <button class="button button-creative">Discover</button>
            </div>
        </div>
    </div>
</div>
```

```css
/* Modern card component system with border radius variations */
:root {
    /* Border radius scale */
    --radius-basic: 8px;
    --radius-rounded: 16px;
    --radius-extra: 24px;
    --radius-pill: 9999px;
    --radius-circle: 50%;

    /* Color system */
    --color-primary: #3b82f6;
    --color-secondary: #8b5cf6;
    --color-accent: #10b981;
    --color-gray-50: #f9fafb;
    --color-gray-100: #f3f4f6;
    --color-gray-200: #e5e7eb;
    --color-gray-600: #4b5563;
    --color-gray-900: #111827;

    /* Spacing */
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 1.5rem;
    --space-xl: 2rem;
}

/* Gallery container */
.card-gallery {
    max-width: 1200px;
    margin: 2rem auto;
    padding: 1rem;
}

.card-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: var(--space-xl);
}

/* Base card styles */
.card {
    background: white;
    overflow: hidden;
    box-shadow:
        0 1px 3px rgba(0, 0, 0, 0.1),
        0 1px 2px rgba(0, 0, 0, 0.06);
    transition: all 0.3s ease;
    display: flex;
    flex-direction: column;
    height: fit-content;
}

.card:hover {
    transform: translateY(-2px);
    box-shadow:
        0 4px 6px rgba(0, 0, 0, 0.1),
        0 2px 4px rgba(0, 0, 0, 0.06);
}

/* Card variants */
.card-basic {
    border-radius: var(--radius-basic);
}

.card-rounded {
    border-radius: var(--radius-rounded);
}

.card-extra-rounded {
    border-radius: var(--radius-extra);
}

.card-asymmetric {
    border-radius: 24px 8px 24px 8px;
}

/* Card components */
.card-image {
    aspect-ratio: 3/2;
    overflow: hidden;
    background-color: var(--color-gray-100);
}

.card-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
}

.card:hover .card-image img {
    transform: scale(1.05);
}

.card-header {
    padding: var(--space-lg);
    border-bottom: 1px solid var(--color-gray-200);
    display: flex;
    align-items: center;
    gap: var(--space-md);
}

.card-extra-rounded .card-header {
    padding-bottom: var(--space-md);
}

.avatar-container {
    flex-shrink: 0;
}

.avatar {
    width: 60px;
    height: 60px;
    border-radius: var(--radius-circle);
    object-fit: cover;
    border: 3px solid white;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card-meta {
    flex: 1;
}

.card-title {
    font-size: 1.25rem;
    font-weight: 600;
    color: var(--color-gray-900);
    margin: 0 0 var(--space-sm) 0;
    line-height: 1.3;
}

.card-subtitle {
    font-size: 0.875rem;
    color: var(--color-gray-600);
    margin: 0;
}

.card-body {
    padding: var(--space-lg);
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: var(--space-md);
}

.card-body p {
    color: var(--color-gray-600);
    line-height: 1.6;
    margin: 0;
}

.badge-container {
    display: flex;
    gap: var(--space-sm);
    flex-wrap: wrap;
}

.badge {
    padding: 0.25rem 0.75rem;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    border-radius: var(--radius-pill);
}

.badge-primary {
    background-color: rgba(59, 130, 246, 0.1);
    color: var(--color-primary);
}

.badge-secondary {
    background-color: rgba(139, 92, 246, 0.1);
    color: var(--color-secondary);
}

.card-footer {
    padding: var(--space-lg);
    border-top: 1px solid var(--color-gray-200);
    background-color: var(--color-gray-50);
}

/* Button styles */
.button {
    padding: 0.75rem 1.5rem;
    border: none;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.875rem;
}

.button-basic {
    border-radius: var(--radius-basic);
    background-color: var(--color-primary);
    color: white;
}

.button-rounded {
    border-radius: var(--radius-rounded);
    background-color: var(--color-accent);
    color: white;
}

.button-pill {
    border-radius: var(--radius-pill);
    background-color: var(--color-secondary);
    color: white;
}

.button-creative {
    border-radius: 16px 4px 16px 4px;
    background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
    color: white;
}

.button:hover {
    transform: translateY(-1px);
    opacity: 0.9;
}

.button:active {
    transform: translateY(0);
}

/* Responsive adjustments */
@media (max-width: 640px) {
    .card-container {
        grid-template-columns: 1fr;
        gap: var(--space-lg);
    }

    .card-header {
        padding: var(--space-md);
    }

    .card-body {
        padding: var(--space-md);
    }

    .card-footer {
        padding: var(--space-md);
    }

    .avatar {
        width: 50px;
        height: 50px;
    }
}
```

### **Example 2: Interactive Button Collection**

```html
<div class="button-showcase">
    <div class="button-section">
        <h3 class="section-title">Border Radius Variations</h3>
        <div class="button-grid">
            <button class="btn btn-sharp">Sharp Corners</button>
            <button class="btn btn-subtle">Subtle Radius</button>
            <button class="btn btn-rounded">Rounded</button>
            <button class="btn btn-extra-rounded">Extra Rounded</button>
            <button class="btn btn-pill">Pill Shape</button>
            <button class="btn btn-circle">●</button>
        </div>
    </div>

    <div class="button-section">
        <h3 class="section-title">Creative Shapes</h3>
        <div class="button-grid">
            <button class="btn btn-asymmetric">Asymmetric</button>
            <button class="btn btn-organic">Organic</button>
            <button class="btn btn-speech">Speech Bubble</button>
            <button class="btn btn-ticket">Ticket</button>
            <button class="btn btn-diamond">Diamond</button>
            <button class="btn btn-squircle">Squircle</button>
        </div>
    </div>

    <div class="button-section">
        <h3 class="section-title">Interactive Effects</h3>
        <div class="button-grid">
            <button class="btn btn-morph">Morphing</button>
            <button class="btn btn-pulse">Pulsing</button>
            <button class="btn btn-grow">Growing</button>
            <button class="btn btn-rotate">Rotating</button>
            <button class="btn btn-wave">Wave</button>
            <button class="btn btn-flip">Flip</button>
        </div>
    </div>
</div>
```

```css
/* Interactive button collection with creative border radius */
.button-showcase {
    max-width: 800px;
    margin: 2rem auto;
    padding: 2rem;
    background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
    border-radius: 20px;
}

.button-section {
    margin-bottom: 3rem;
}

.section-title {
    font-size: 1.5rem;
    font-weight: 700;
    color: #1f2937;
    margin: 0 0 1.5rem 0;
    text-align: center;
}

.button-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 1rem;
    justify-items: center;
}

/* Base button styles */
.btn {
    padding: 0.875rem 1.5rem;
    border: none;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 0.875rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    position: relative;
    overflow: hidden;
    min-width: 120px;
    background-color: #3b82f6;
    color: white;
}

/* Border radius variations */
.btn-sharp {
    border-radius: 0;
    background-color: #ef4444;
}

.btn-subtle {
    border-radius: 4px;
    background-color: #f59e0b;
}

.btn-rounded {
    border-radius: 12px;
    background-color: #10b981;
}

.btn-extra-rounded {
    border-radius: 20px;
    background-color: #8b5cf6;
}

.btn-pill {
    border-radius: 9999px;
    background-color: #06b6d4;
}

.btn-circle {
    border-radius: 50%;
    width: 60px;
    height: 60px;
    min-width: 60px;
    padding: 0;
    font-size: 1.5rem;
    background-color: #ec4899;
}

/* Creative shapes */
.btn-asymmetric {
    border-radius: 20px 5px 20px 5px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.btn-organic {
    border-radius: 25px 15px 30px 10px;
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.btn-speech {
    border-radius: 18px 18px 18px 3px;
    background-color: #3b82f6;
    position: relative;
}

.btn-speech::after {
    content: '';
    position: absolute;
    bottom: -6px;
    left: 15px;
    width: 0;
    height: 0;
    border-left: 6px solid transparent;
    border-right: 6px solid transparent;
    border-top: 6px solid #3b82f6;
}

.btn-ticket {
    border-radius: 12px;
    background-color: #f59e0b;
    position: relative;
    border: 2px dashed #ffffff30;
}

.btn-ticket::before,
.btn-ticket::after {
    content: '';
    position: absolute;
    top: 50%;
    width: 12px;
    height: 12px;
    background-color: #f8fafc;
    border-radius: 50%;
    transform: translateY(-50%);
}

.btn-ticket::before {
    left: -6px;
}

.btn-ticket::after {
    right: -6px;
}

.btn-diamond {
    border-radius: 0;
    background-color: #8b5cf6;
    transform: rotate(45deg);
    width: 60px;
    height: 60px;
    min-width: 60px;
    padding: 0;
}

.btn-diamond:hover {
    transform: rotate(45deg) scale(1.1);
}

.btn-squircle {
    border-radius: 30%;
    background-color: #10b981;
}

/* Interactive effects */
.btn-morph {
    border-radius: 8px;
    background-color: #3b82f6;
}

.btn-morph:hover {
    border-radius: 9999px;
    padding: 0.875rem 2rem;
}

.btn-pulse {
    border-radius: 12px;
    background-color: #ec4899;
    animation: pulse-radius 2s ease-in-out infinite;
}

@keyframes pulse-radius {
    0%, 100% {
        border-radius: 12px;
        transform: scale(1);
    }
    50% {
        border-radius: 50%;
        transform: scale(1.05);
    }
}

.btn-grow {
    border-radius: 8px;
    background-color: #f59e0b;
}

.btn-grow:hover {
    border-radius: 20px;
    transform: scale(1.1);
    padding: 1rem 2rem;
}

.btn-rotate {
    border-radius: 15px 5px 15px 5px;
    background: linear-gradient(45deg, #667eea, #764ba2);
}

.btn-rotate:hover {
    transform: rotate(5deg);
    border-radius: 5px 15px 5px 15px;
}

.btn-wave {
    border-radius: 20px;
    background: linear-gradient(45deg, #06b6d4, #3b82f6);
    animation: wave-radius 3s ease-in-out infinite;
}

@keyframes wave-radius {
    0%, 100% {
        border-radius: 20px;
    }
    25% {
        border-radius: 20px 5px 20px 5px;
    }
    50% {
        border-radius: 5px 20px 5px 20px;
    }
    75% {
        border-radius: 20px 5px 20px 5px;
    }
}

.btn-flip {
    border-radius: 16px;
    background-color: #8b5cf6;
    transform-style: preserve-3d;
    transition: transform 0.6s;
}

.btn-flip:hover {
    transform: rotateY(180deg);
    border-radius: 4px;
}

/* Hover effects */
.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.btn:active {
    transform: translateY(0);
}

/* Override specific hover transforms */
.btn-circle:hover,
.btn-diamond:hover,
.btn-morph:hover,
.btn-grow:hover,
.btn-rotate:hover,
.btn-flip:hover {
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

/* Responsive adjustments */
@media (max-width: 640px) {
    .button-grid {
        grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
        gap: 0.75rem;
    }

    .btn {
        padding: 0.75rem 1rem;
        font-size: 0.75rem;
        min-width: 100px;
    }

    .btn-circle {
        width: 50px;
        height: 50px;
        min-width: 50px;
    }

    .btn-diamond {
        width: 50px;
        height: 50px;
        min-width: 50px;
    }
}

/* Focus states for accessibility */
.btn:focus {
    outline: none;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.4);
}

/* Disabled state */
.btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
}

.btn:disabled:hover {
    transform: none;
    box-shadow: none;
}
```

---

## 🏁 **Summary**

CSS Border Radius transforms sharp rectangular elements into smooth, modern designs. Key takeaways:

### **Core Concepts**
- **Basic Syntax** - border-radius: value creates rounded corners on all sides
- **Individual Control** - border-top-left-radius, etc. for corner-specific styling
- **Multiple Values** - Support for horizontal/vertical radii and per-corner specification
- **Units** - px, rem, em, %, and viewport units for flexible sizing
- **Elliptical Corners** - Different horizontal and vertical radii for complex shapes

### **Shape Creation**
- **Geometric Shapes** - Circles (50%), pills (large values), and custom curves
- **Interface Elements** - Buttons, cards, inputs with appropriate rounding levels
- **Creative Shapes** - Organic forms, speech bubbles, and artistic elements
- **Complex Designs** - Asymmetric rounding and multi-radius specifications

### **Responsive Design**
- **Adaptive Scaling** - CSS custom properties for consistent cross-device experiences
- **Fluid Radius** - clamp() for smooth scaling with viewport changes
- **Container Queries** - Component-aware radius adjustments
- **Content Awareness** - Radius that respects content and context

### **Modern Techniques**
- **CSS Custom Properties** - Systematic radius scales and theme support
- **Interactive States** - Hover, focus, and active state radius changes
- **Animations** - Smooth radius transitions and morphing effects
- **Component Systems** - Consistent radius patterns across design systems

### **Best Practices**
- **Consistency** - Use systematic radius scales across projects
- **Accessibility** - Maintain focus indicators with border radius
- **Performance** - Avoid excessive radius animations on low-powered devices
- **Content Respect** - Ensure radius doesn't interfere with text readability
- **Overflow Handling** - Use overflow: hidden when radius contains content
- **Progressive Enhancement** - Provide fallbacks for older browser support

### **Design Principles**
- **Visual Hierarchy** - Different radius levels for component importance
- **Brand Expression** - Radius as part of design language and personality
- **User Experience** - Appropriate rounding for touch targets and interactions
- **Content Context** - Radius that enhances rather than distracts from content
- **Scale Harmony** - Radius proportional to element size and overall design

### **Advanced Applications**
- **Component Variants** - Multiple radius options for flexible components
- **Interactive Feedback** - Radius changes for state communication
- **Creative Layouts** - Artistic and unique interface elements
- **Mobile Optimization** - Touch-friendly radius sizing for mobile interfaces
- **Loading States** - Radius animations for progress indication

### **Next Steps**
- Practice creating comprehensive radius systems with CSS custom properties
- Master complex shape creation with multiple radius values
- Learn responsive radius techniques for all device types
- Study design systems and their radius implementation patterns
- Explore CSS animations and transitions with border radius
- Develop accessibility-conscious radius strategies

---

**[← Previous: Margin & Padding](../10-Margin-Padding/README.md)** | **[Next: Transform & Animation →](../12-Transform-Animation/README.md)**

---

*Round the corners, round the experience! 🔄*