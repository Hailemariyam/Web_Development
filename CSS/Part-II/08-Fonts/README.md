# 🔤 CSS Fonts - Mastering Typography and Text Styling

## 📋 **Learning Overview**
Typography is the art and technique of arranging type to make written language legible, readable, and appealing. CSS font properties give you complete control over text appearance, from basic font families to advanced OpenType features. This lesson covers everything you need to know about styling text professionally and creating beautiful typography on the web.

### **Why Font Properties Matter**
- **Readability** - Ensure text is clear and easy to read across all devices
- **Brand Identity** - Express personality and maintain brand consistency
- **User Experience** - Guide users through content with typographic hierarchy
- **Accessibility** - Support diverse users with appropriate font choices
- **Performance** - Optimize font loading for fast, smooth experiences

---

## 🎯 **Learning Objectives**

By the end of this lesson, you will:
- **Master Font Properties** - Use font-family, size, weight, style, and advanced properties
- **Implement Font Loading** - Load custom fonts efficiently and handle fallbacks
- **Create Typographic Hierarchy** - Establish clear visual hierarchy with typography
- **Ensure Accessibility** - Choose fonts that support all users and devices
- **Optimize Performance** - Use modern font loading techniques for speed
- **Apply Advanced Features** - Use OpenType features and variable fonts

---

## 📝 **Font Family**

Font family is the foundation of typography, defining which typeface to use:

### **1. Font Family Basics**

```css
/* Generic font families (always available) */
.generic-fonts {
    font-family: serif;             /* Times New Roman, Georgia, etc. */
    font-family: sans-serif;        /* Arial, Helvetica, etc. */
    font-family: monospace;         /* Courier, Monaco, etc. */
    font-family: cursive;           /* Comic Sans, Bradley Hand, etc. */
    font-family: fantasy;           /* Impact, Papyrus, etc. */
}

/* Named font families */
.named-fonts {
    font-family: "Times New Roman";  /* Specific font name */
    font-family: Arial;             /* Common sans-serif */
    font-family: Georgia;           /* Web-safe serif */
    font-family: "Courier New";     /* Monospace font */
    font-family: Helvetica;         /* Classic sans-serif */
}

/* Font stacks (fallback system) */
.font-stacks {
    /* Modern sans-serif stack */
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
                 'Helvetica Neue', Arial, sans-serif;

    /* Classic serif stack */
    font-family: Georgia, 'Times New Roman', Times, serif;

    /* Monospace stack */
    font-family: 'SF Mono', Monaco, 'Inconsolata', 'Roboto Mono',
                 'Source Code Pro', Menlo, 'Courier New', monospace;

    /* System font stack */
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI',
                 Roboto, sans-serif;
}
```

### **2. Custom Font Loading**

```css
/* @font-face declaration */
@font-face {
    font-family: 'CustomFont';
    src: url('customfont.woff2') format('woff2'),
         url('customfont.woff') format('woff'),
         url('customfont.ttf') format('truetype');
    font-weight: normal;
    font-style: normal;
    font-display: swap;             /* Improve loading performance */
}

/* Multiple font weights */
@font-face {
    font-family: 'OpenSans';
    src: url('opensans-light.woff2') format('woff2');
    font-weight: 300;
    font-style: normal;
    font-display: swap;
}

@font-face {
    font-family: 'OpenSans';
    src: url('opensans-regular.woff2') format('woff2');
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}

@font-face {
    font-family: 'OpenSans';
    src: url('opensans-bold.woff2') format('woff2');
    font-weight: 700;
    font-style: normal;
    font-display: swap;
}

/* Using custom fonts */
.custom-font-text {
    font-family: 'CustomFont', Arial, sans-serif;
}

.opensans-text {
    font-family: 'OpenSans', 'Helvetica Neue', Arial, sans-serif;
}

/* Google Fonts integration */
/* In HTML: <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet"> */
.google-font {
    font-family: 'Inter', sans-serif;
}
```

### **3. Font Display Strategies**

```css
/* Font display options for loading optimization */
@font-face {
    font-family: 'WebFont';
    src: url('webfont.woff2') format('woff2');

    /* Font display strategies */
    font-display: auto;             /* Browser default behavior */
    font-display: block;            /* Block text until font loads */
    font-display: swap;             /* Show fallback, then swap (recommended) */
    font-display: fallback;         /* Brief invisible period, then fallback */
    font-display: optional;         /* Use only if loads quickly */
}

/* Preloading critical fonts */
/* In HTML: <link rel="preload" href="critical-font.woff2" as="font" type="font/woff2" crossorigin> */

/* Font loading with CSS custom properties */
:root {
    --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    --font-secondary: Georgia, 'Times New Roman', serif;
    --font-mono: 'SF Mono', 'Monaco', 'Inconsolata', monospace;
}

.font-primary { font-family: var(--font-primary); }
.font-secondary { font-family: var(--font-secondary); }
.font-mono { font-family: var(--font-mono); }
```

---

## 📏 **Font Size**

Font size controls the scale of text and is crucial for readability:

### **1. Font Size Units**

```css
/* Absolute units */
.absolute-sizes {
    font-size: 16px;                /* Pixels - most common */
    font-size: 12pt;                /* Points - print media */
    font-size: 1cm;                 /* Centimeters - rarely used */
    font-size: 1in;                 /* Inches - rarely used */
}

/* Relative units */
.relative-sizes {
    font-size: 1em;                 /* Relative to parent font size */
    font-size: 1.2em;               /* 120% of parent font size */
    font-size: 100%;                /* Same as parent font size */
    font-size: 1.5rem;              /* Relative to root font size */
    font-size: 2rem;                /* 2x root font size */
}

/* Viewport units */
.viewport-sizes {
    font-size: 4vw;                 /* 4% of viewport width */
    font-size: 3vh;                 /* 3% of viewport height */
    font-size: 2vmin;               /* 2% of smaller viewport dimension */
    font-size: 3vmax;               /* 3% of larger viewport dimension */
}

/* CSS custom properties for consistent sizing */
:root {
    --font-size-xs: 0.75rem;        /* 12px */
    --font-size-sm: 0.875rem;       /* 14px */
    --font-size-base: 1rem;         /* 16px */
    --font-size-lg: 1.125rem;       /* 18px */
    --font-size-xl: 1.25rem;        /* 20px */
    --font-size-2xl: 1.5rem;        /* 24px */
    --font-size-3xl: 1.875rem;      /* 30px */
    --font-size-4xl: 2.25rem;       /* 36px */
    --font-size-5xl: 3rem;          /* 48px */
    --font-size-6xl: 3.75rem;       /* 60px */
}

.size-scale {
    font-size: var(--font-size-base);
}
```

### **2. Responsive Font Sizing**

```css
/* Mobile-first responsive typography */
.responsive-heading {
    font-size: 1.5rem;              /* Mobile base */
}

@media (min-width: 768px) {
    .responsive-heading {
        font-size: 2rem;            /* Tablet */
    }
}

@media (min-width: 1024px) {
    .responsive-heading {
        font-size: 2.5rem;          /* Desktop */
    }
}

/* Fluid typography with clamp() */
.fluid-typography {
    font-size: clamp(1rem, 2.5vw, 2rem);
    /* Min: 1rem, Preferred: 2.5vw, Max: 2rem */
}

.hero-title {
    font-size: clamp(2rem, 5vw + 1rem, 4rem);
    /* Scales smoothly from 2rem to 4rem */
}

/* Advanced fluid scaling */
.article-title {
    font-size: calc(1.5rem + 1.5vw);
    /* Combines fixed and variable components */
}

/* Container query typography (when supported) */
@container (min-width: 400px) {
    .container-text {
        font-size: 1.2rem;
    }
}
```

### **3. Typographic Scale**

```css
/* Modular scale system */
:root {
    --ratio: 1.25;                  /* Major third ratio */
    --font-size-1: 1rem;
    --font-size-2: calc(var(--font-size-1) * var(--ratio));     /* 1.25rem */
    --font-size-3: calc(var(--font-size-2) * var(--ratio));     /* 1.563rem */
    --font-size-4: calc(var(--font-size-3) * var(--ratio));     /* 1.953rem */
    --font-size-5: calc(var(--font-size-4) * var(--ratio));     /* 2.441rem */
    --font-size-6: calc(var(--font-size-5) * var(--ratio));     /* 3.052rem */
}

/* Semantic font sizes */
.heading-1 { font-size: var(--font-size-6); }
.heading-2 { font-size: var(--font-size-5); }
.heading-3 { font-size: var(--font-size-4); }
.heading-4 { font-size: var(--font-size-3); }
.heading-5 { font-size: var(--font-size-2); }
.heading-6 { font-size: var(--font-size-1); }

/* Body text variations */
.text-lg { font-size: var(--font-size-2); }
.text-base { font-size: var(--font-size-1); }
.text-sm { font-size: calc(var(--font-size-1) / var(--ratio)); }
.text-xs { font-size: calc(var(--font-size-1) / var(--ratio) / var(--ratio)); }
```

---

## ⚖️ **Font Weight**

Font weight controls the thickness or boldness of text:

### **1. Font Weight Values**

```css
/* Numeric font weights */
.font-weights {
    font-weight: 100;               /* Thin */
    font-weight: 200;               /* Extra Light */
    font-weight: 300;               /* Light */
    font-weight: 400;               /* Normal/Regular */
    font-weight: 500;               /* Medium */
    font-weight: 600;               /* Semi Bold */
    font-weight: 700;               /* Bold */
    font-weight: 800;               /* Extra Bold */
    font-weight: 900;               /* Black */
}

/* Keyword font weights */
.font-weight-keywords {
    font-weight: normal;            /* Same as 400 */
    font-weight: bold;              /* Same as 700 */
    font-weight: lighter;           /* Lighter than parent */
    font-weight: bolder;            /* Bolder than parent */
}

/* CSS custom properties for consistent weights */
:root {
    --font-weight-thin: 100;
    --font-weight-light: 300;
    --font-weight-normal: 400;
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --font-weight-bold: 700;
    --font-weight-extrabold: 800;
    --font-weight-black: 900;
}

/* Semantic weight classes */
.font-thin { font-weight: var(--font-weight-thin); }
.font-light { font-weight: var(--font-weight-light); }
.font-normal { font-weight: var(--font-weight-normal); }
.font-medium { font-weight: var(--font-weight-medium); }
.font-semibold { font-weight: var(--font-weight-semibold); }
.font-bold { font-weight: var(--font-weight-bold); }
.font-extrabold { font-weight: var(--font-weight-extrabold); }
.font-black { font-weight: var(--font-weight-black); }
```

### **2. Variable Font Weights**

```css
/* Variable fonts with weight axis */
@font-face {
    font-family: 'VariableFont';
    src: url('variable-font.woff2') format('woff2-variations');
    font-weight: 100 900;           /* Weight range */
    font-display: swap;
}

/* Using variable font weights */
.variable-weight {
    font-family: 'VariableFont', sans-serif;
    font-weight: 350;               /* Custom weight between standards */
}

/* Animated font weight */
.weight-animation {
    font-family: 'VariableFont', sans-serif;
    font-weight: 400;
    transition: font-weight 0.3s ease;
}

.weight-animation:hover {
    font-weight: 700;
}

/* Dynamic weight with CSS custom properties */
.dynamic-weight {
    font-family: 'VariableFont', sans-serif;
    font-weight: var(--dynamic-weight, 400);
}

/* Context-sensitive weights */
.card-title {
    font-weight: var(--font-weight-semibold);
}

.card-subtitle {
    font-weight: var(--font-weight-medium);
}

.card-body {
    font-weight: var(--font-weight-normal);
}

.card-caption {
    font-weight: var(--font-weight-light);
}
```

---

## 💫 **Font Style**

Font style controls italic, oblique, and normal text styling:

### **1. Font Style Options**

```css
/* Font style values */
.font-styles {
    font-style: normal;             /* Default upright text */
    font-style: italic;             /* True italic (designed) */
    font-style: oblique;            /* Slanted regular text */
    font-style: oblique 15deg;      /* Oblique with specific angle */
}

/* Semantic style classes */
.text-normal { font-style: normal; }
.text-italic { font-style: italic; }
.text-oblique { font-style: oblique; }

/* Emphasis and stress */
.emphasis {
    font-style: italic;
    font-weight: 500;
}

.strong-emphasis {
    font-style: italic;
    font-weight: 700;
}

/* Quote styling */
.quote-text {
    font-style: italic;
    color: #6b7280;
    border-left: 4px solid #d1d5db;
    padding-left: 20px;
    margin: 20px 0;
}

/* Citation styling */
.citation {
    font-style: italic;
    font-size: 0.9em;
    color: #9ca3af;
}

/* Foreign language text */
.foreign-text {
    font-style: italic;
    text-decoration: underline;
    text-decoration-style: dotted;
}
```

### **2. Advanced Font Style Techniques**

```css
/* Variable fonts with italic axis */
@font-face {
    font-family: 'VariableItalic';
    src: url('variable-italic.woff2') format('woff2-variations');
    font-style: oblique 0deg 20deg;  /* Italic range */
    font-display: swap;
}

/* Custom italic angles */
.custom-italic {
    font-family: 'VariableItalic', serif;
    font-style: oblique 12deg;      /* Custom angle */
}

/* Animated italic */
.italic-animation {
    font-family: 'VariableItalic', serif;
    font-style: oblique 0deg;
    transition: font-style 0.3s ease;
}

.italic-animation:hover {
    font-style: oblique 15deg;
}

/* Contextual italics */
.article-content em {
    font-style: italic;
    color: #1f2937;
    font-weight: 500;
}

.article-content cite {
    font-style: italic;
    color: #6b7280;
}

.article-content .technical-term {
    font-style: italic;
    font-weight: 600;
    color: #3b82f6;
}
```

---

## 📏 **Advanced Font Properties**

### **1. Line Height**

```css
/* Line height options */
.line-height-options {
    line-height: normal;            /* Browser default */
    line-height: 1;                 /* No extra space */
    line-height: 1.5;               /* 1.5x font size */
    line-height: 150%;              /* Same as 1.5 */
    line-height: 24px;              /* Fixed pixel value */
    line-height: 1.5rem;            /* Fixed rem value */
}

/* Optimal line heights for readability */
.readable-text {
    line-height: 1.6;               /* Good for body text */
}

.heading-text {
    line-height: 1.2;               /* Tighter for headings */
}

.small-text {
    line-height: 1.4;               /* Moderate for small text */
}

/* Responsive line height */
.responsive-line-height {
    line-height: 1.4;
}

@media (min-width: 768px) {
    .responsive-line-height {
        line-height: 1.6;           /* More breathing room on larger screens */
    }
}

/* CSS custom properties for line height */
:root {
    --line-height-tight: 1.25;
    --line-height-snug: 1.375;
    --line-height-normal: 1.5;
    --line-height-relaxed: 1.625;
    --line-height-loose: 2;
}

.line-height-scale {
    line-height: var(--line-height-normal);
}
```

### **2. Letter Spacing**

```css
/* Letter spacing (tracking) */
.letter-spacing {
    letter-spacing: normal;         /* Default spacing */
    letter-spacing: 0.1em;          /* Relative spacing */
    letter-spacing: 2px;            /* Fixed pixel spacing */
    letter-spacing: -0.05em;        /* Tighter spacing */
}

/* Contextual letter spacing */
.uppercase-text {
    text-transform: uppercase;
    letter-spacing: 0.1em;          /* Increase for readability */
}

.heading-tight {
    letter-spacing: -0.025em;       /* Slightly tighter for large text */
}

.button-text {
    letter-spacing: 0.05em;         /* Slightly looser for buttons */
}

.monospace-code {
    font-family: monospace;
    letter-spacing: -0.02em;        /* Adjust monospace spacing */
}

/* CSS custom properties for letter spacing */
:root {
    --letter-spacing-tighter: -0.05em;
    --letter-spacing-tight: -0.025em;
    --letter-spacing-normal: 0em;
    --letter-spacing-wide: 0.025em;
    --letter-spacing-wider: 0.05em;
    --letter-spacing-widest: 0.1em;
}

/* Responsive letter spacing */
.responsive-spacing {
    letter-spacing: var(--letter-spacing-normal);
}

@media (min-width: 1024px) {
    .responsive-spacing {
        letter-spacing: var(--letter-spacing-wide);
    }
}
```

### **3. Word Spacing**

```css
/* Word spacing */
.word-spacing {
    word-spacing: normal;           /* Default word spacing */
    word-spacing: 0.2em;            /* Increase word spacing */
    word-spacing: 4px;              /* Fixed pixel spacing */
    word-spacing: -0.1em;           /* Decrease word spacing */
}

/* Contextual word spacing */
.justified-text {
    text-align: justify;
    word-spacing: 0.1em;            /* Help with justification */
}

.display-text {
    word-spacing: 0.05em;           /* Subtle adjustment for large text */
}

.condensed-text {
    word-spacing: -0.05em;          /* Tighter for space-constrained areas */
}
```

---

## 🎨 **Text Styling Properties**

### **1. Text Transform**

```css
/* Text transformation */
.text-transform {
    text-transform: none;           /* No transformation */
    text-transform: uppercase;      /* ALL UPPERCASE */
    text-transform: lowercase;      /* all lowercase */
    text-transform: capitalize;     /* First Letter Of Each Word */
    text-transform: full-width;     /* ｆｕｌｌ－ｗｉｄｔｈ */
}

/* Semantic text transform classes */
.text-uppercase { text-transform: uppercase; }
.text-lowercase { text-transform: lowercase; }
.text-capitalize { text-transform: capitalize; }

/* Contextual transforms */
.nav-link {
    text-transform: uppercase;
    letter-spacing: 0.1em;
    font-weight: 600;
}

.form-label {
    text-transform: uppercase;
    font-size: 0.875rem;
    letter-spacing: 0.05em;
    color: #6b7280;
}

.button-text {
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-weight: 600;
}
```

### **2. Text Decoration**

```css
/* Text decoration options */
.text-decoration {
    text-decoration: none;                    /* No decoration */
    text-decoration: underline;               /* Underline */
    text-decoration: overline;                /* Line above */
    text-decoration: line-through;            /* Strike through */
    text-decoration: underline overline;      /* Multiple lines */
}

/* Text decoration styling */
.styled-decoration {
    text-decoration: underline;
    text-decoration-color: #3b82f6;          /* Color of decoration */
    text-decoration-style: solid;            /* solid, dashed, dotted, wavy */
    text-decoration-thickness: 2px;          /* Thickness of line */
    text-underline-offset: 4px;              /* Distance from text */
}

/* Modern link styling */
.modern-link {
    color: #3b82f6;
    text-decoration: none;
    border-bottom: 2px solid transparent;
    transition: all 0.2s ease;
}

.modern-link:hover {
    border-bottom-color: #3b82f6;
}

/* Animated underlines */
.animated-underline {
    position: relative;
    text-decoration: none;
    color: #1f2937;
}

.animated-underline::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 0;
    width: 0;
    height: 2px;
    background-color: #3b82f6;
    transition: width 0.3s ease;
}

.animated-underline:hover::after {
    width: 100%;
}

/* Stylized emphasis */
.highlight-text {
    background: linear-gradient(120deg, #fbbf24 0%, #fbbf24 100%);
    background-repeat: no-repeat;
    background-size: 100% 0.3em;
    background-position: 0 88%;
}

.strikethrough-subtle {
    text-decoration: line-through;
    text-decoration-color: #d1d5db;
    text-decoration-thickness: 1px;
    opacity: 0.7;
}
```

### **3. Text Shadow**

```css
/* Text shadow effects */
.text-shadow {
    /* Basic shadow: x-offset y-offset blur color */
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);

    /* Multiple shadows */
    text-shadow:
        1px 1px 2px rgba(0, 0, 0, 0.3),
        2px 2px 4px rgba(0, 0, 0, 0.1);

    /* Glow effect */
    text-shadow: 0 0 10px rgba(59, 130, 246, 0.7);

    /* Embossed effect */
    text-shadow: 1px 1px 0px #ffffff;
}

/* Practical text shadow examples */
.hero-title {
    color: white;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
}

.logo-text {
    color: #1f2937;
    text-shadow: 1px 1px 0px rgba(255, 255, 255, 0.8);
}

.neon-text {
    color: #ffffff;
    text-shadow:
        0 0 5px #00ff00,
        0 0 10px #00ff00,
        0 0 15px #00ff00,
        0 0 20px #00ff00;
}

.retro-text {
    color: #ff6b6b;
    text-shadow:
        3px 3px 0px #4ecdc4,
        6px 6px 0px #45b7d1;
}

/* Subtle professional shadows */
.card-title {
    color: #1f2937;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.button-text {
    color: white;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Complete Typography System**

```html
<div class="typography-showcase">
    <h1 class="display-1">Display Heading</h1>
    <h1 class="h1">Main Heading</h1>
    <h2 class="h2">Section Heading</h2>
    <h3 class="h3">Subsection Heading</h3>
    <h4 class="h4">Article Heading</h4>
    <h5 class="h5">Component Heading</h5>
    <h6 class="h6">Small Heading</h6>

    <p class="lead">This is a lead paragraph that introduces the main content with larger, more prominent text.</p>

    <p class="body-large">This is large body text for improved readability in articles and main content areas.</p>

    <p class="body">This is standard body text used for most content. It provides good readability while maintaining efficient use of space.</p>

    <p class="body-small">This is small body text used for secondary information, captions, and metadata.</p>

    <p class="caption">This is caption text used for image descriptions and fine print.</p>

    <div class="code-block">
        <code>This is inline code text</code>
        <pre>This is preformatted code block text
with preserved spacing and formatting</pre>
    </div>
</div>
```

```css
/* Complete typography system */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
    /* Font families */
    --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    --font-serif: Georgia, 'Times New Roman', Times, serif;
    --font-mono: 'JetBrains Mono', 'SF Mono', Monaco, 'Inconsolata', monospace;

    /* Font sizes - modular scale (1.25 ratio) */
    --font-size-xs: 0.75rem;        /* 12px */
    --font-size-sm: 0.875rem;       /* 14px */
    --font-size-base: 1rem;         /* 16px */
    --font-size-lg: 1.125rem;       /* 18px */
    --font-size-xl: 1.25rem;        /* 20px */
    --font-size-2xl: 1.5rem;        /* 24px */
    --font-size-3xl: 1.875rem;      /* 30px */
    --font-size-4xl: 2.25rem;       /* 36px */
    --font-size-5xl: 3rem;          /* 48px */
    --font-size-6xl: 3.75rem;       /* 60px */
    --font-size-7xl: 4.5rem;        /* 72px */

    /* Font weights */
    --font-weight-light: 300;
    --font-weight-normal: 400;
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --font-weight-bold: 700;

    /* Line heights */
    --line-height-tight: 1.25;
    --line-height-snug: 1.375;
    --line-height-normal: 1.5;
    --line-height-relaxed: 1.625;
    --line-height-loose: 2;

    /* Letter spacing */
    --letter-spacing-tighter: -0.05em;
    --letter-spacing-tight: -0.025em;
    --letter-spacing-normal: 0em;
    --letter-spacing-wide: 0.025em;
    --letter-spacing-wider: 0.05em;
    --letter-spacing-widest: 0.1em;
}

/* Base typography */
body {
    font-family: var(--font-sans);
    font-size: var(--font-size-base);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-normal);
    color: #1f2937;
    letter-spacing: var(--letter-spacing-normal);
}

/* Display and heading styles */
.display-1 {
    font-size: clamp(3rem, 8vw, var(--font-size-7xl));
    font-weight: var(--font-weight-bold);
    line-height: var(--line-height-tight);
    letter-spacing: var(--letter-spacing-tighter);
    margin: 0 0 1rem 0;
    color: #111827;
}

.h1 {
    font-size: clamp(2.25rem, 6vw, var(--font-size-5xl));
    font-weight: var(--font-weight-bold);
    line-height: var(--line-height-tight);
    letter-spacing: var(--letter-spacing-tight);
    margin: 0 0 0.75rem 0;
    color: #111827;
}

.h2 {
    font-size: clamp(1.875rem, 4vw, var(--font-size-4xl));
    font-weight: var(--font-weight-bold);
    line-height: var(--line-height-snug);
    letter-spacing: var(--letter-spacing-tight);
    margin: 0 0 0.75rem 0;
    color: #111827;
}

.h3 {
    font-size: clamp(1.5rem, 3vw, var(--font-size-3xl));
    font-weight: var(--font-weight-semibold);
    line-height: var(--line-height-snug);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 0.5rem 0;
    color: #1f2937;
}

.h4 {
    font-size: clamp(1.25rem, 2.5vw, var(--font-size-2xl));
    font-weight: var(--font-weight-semibold);
    line-height: var(--line-height-snug);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 0.5rem 0;
    color: #1f2937;
}

.h5 {
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-semibold);
    line-height: var(--line-height-normal);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 0.5rem 0;
    color: #374151;
}

.h6 {
    font-size: var(--font-size-lg);
    font-weight: var(--font-weight-medium);
    line-height: var(--line-height-normal);
    letter-spacing: var(--letter-spacing-wide);
    margin: 0 0 0.5rem 0;
    color: #374151;
    text-transform: uppercase;
}

/* Body text styles */
.lead {
    font-size: clamp(1.125rem, 2vw, var(--font-size-xl));
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-relaxed);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 1.5rem 0;
    color: #4b5563;
}

.body-large {
    font-size: var(--font-size-lg);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-relaxed);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 1.25rem 0;
    color: #374151;
}

.body {
    font-size: var(--font-size-base);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-normal);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 1rem 0;
    color: #4b5563;
}

.body-small {
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-normal);
    letter-spacing: var(--letter-spacing-normal);
    margin: 0 0 0.75rem 0;
    color: #6b7280;
}

.caption {
    font-size: var(--font-size-xs);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-tight);
    letter-spacing: var(--letter-spacing-wide);
    margin: 0 0 0.5rem 0;
    color: #9ca3af;
    text-transform: uppercase;
}

/* Code styles */
code {
    font-family: var(--font-mono);
    font-size: 0.9em;
    font-weight: var(--font-weight-medium);
    background-color: #f3f4f6;
    color: #e11d48;
    padding: 0.2em 0.4em;
    border-radius: 4px;
    letter-spacing: var(--letter-spacing-normal);
}

pre {
    font-family: var(--font-mono);
    font-size: var(--font-size-sm);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-normal);
    background-color: #1f2937;
    color: #f9fafb;
    padding: 1rem;
    border-radius: 8px;
    overflow-x: auto;
    margin: 1rem 0;
    letter-spacing: var(--letter-spacing-normal);
}

pre code {
    background: none;
    color: inherit;
    padding: 0;
    font-size: inherit;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    :root {
        --line-height-normal: 1.6;
        --line-height-relaxed: 1.7;
    }

    .typography-showcase {
        padding: 1rem;
    }
}
```

### **Example 2: Article Typography Layout**

```html
<article class="article">
    <header class="article-header">
        <h1 class="article-title">The Future of Web Typography</h1>
        <p class="article-subtitle">Exploring modern CSS features for beautiful text</p>
        <div class="article-meta">
            <span class="author">By Jane Smith</span>
            <time class="date" datetime="2024-01-15">January 15, 2024</time>
            <span class="read-time">8 min read</span>
        </div>
    </header>

    <div class="article-content">
        <p class="lead">Typography is the foundation of web design, shaping how users interact with and understand content. With modern CSS, we have unprecedented control over text presentation.</p>

        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. <em>Emphasis text example</em> and <strong>strong importance text</strong> demonstrate inline formatting.</p>

        <blockquote class="quote">
            <p>"Typography is the craft of endowing human language with a durable visual form."</p>
            <cite>Robert Bringhurst</cite>
        </blockquote>

        <h2>Section Heading</h2>
        <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris. Code example: <code>font-display: swap</code> improves loading performance.</p>

        <h3>Subsection with List</h3>
        <ul class="article-list">
            <li>Variable fonts provide flexible typography</li>
            <li>CSS custom properties enable dynamic themes</li>
            <li>Modern loading techniques improve performance</li>
        </ul>

        <h3>Technical Implementation</h3>
        <pre><code>@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap;
}</code></pre>
    </div>

    <footer class="article-footer">
        <div class="tags">
            <span class="tag">Typography</span>
            <span class="tag">CSS</span>
            <span class="tag">Web Design</span>
        </div>
    </footer>
</article>
```

```css
/* Article typography layout */
.article {
    max-width: 65ch;                 /* Optimal reading line length */
    margin: 0 auto;
    padding: 2rem 1rem;
    font-family: var(--font-sans);
}

/* Article header */
.article-header {
    margin-bottom: 3rem;
    text-align: center;
    border-bottom: 1px solid #e5e7eb;
    padding-bottom: 2rem;
}

.article-title {
    font-size: clamp(2rem, 5vw, 3rem);
    font-weight: var(--font-weight-bold);
    line-height: var(--line-height-tight);
    letter-spacing: var(--letter-spacing-tight);
    margin: 0 0 1rem 0;
    color: #111827;
    text-wrap: balance;              /* Better title wrapping */
}

.article-subtitle {
    font-size: clamp(1.125rem, 2.5vw, 1.25rem);
    font-weight: var(--font-weight-normal);
    line-height: var(--line-height-normal);
    color: #6b7280;
    margin: 0 0 1.5rem 0;
    text-wrap: balance;
}

.article-meta {
    display: flex;
    justify-content: center;
    gap: 1rem;
    flex-wrap: wrap;
    font-size: var(--font-size-sm);
    color: #9ca3af;
    text-transform: uppercase;
    letter-spacing: var(--letter-spacing-wider);
    font-weight: var(--font-weight-medium);
}

.article-meta > * {
    position: relative;
}

.article-meta > *:not(:last-child)::after {
    content: '•';
    position: absolute;
    right: -0.6rem;
    color: #d1d5db;
}

/* Article content */
.article-content {
    line-height: var(--line-height-relaxed);
}

.article-content > * + * {
    margin-top: 1.5rem;
}

.article-content h2 {
    font-size: var(--font-size-2xl);
    font-weight: var(--font-weight-semibold);
    line-height: var(--line-height-snug);
    color: #1f2937;
    margin-top: 3rem;
    margin-bottom: 1rem;
}

.article-content h3 {
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-semibold);
    line-height: var(--line-height-snug);
    color: #374151;
    margin-top: 2.5rem;
    margin-bottom: 0.75rem;
}

.article-content p {
    font-size: var(--font-size-base);
    color: #4b5563;
    text-align: left;
    hyphens: auto;                   /* Improved justification */
}

.article-content .lead {
    font-size: var(--font-size-lg);
    font-weight: var(--font-weight-normal);
    color: #374151;
    line-height: var(--line-height-relaxed);
    margin-bottom: 2rem;
}

/* Emphasis and inline elements */
.article-content em {
    font-style: italic;
    font-weight: var(--font-weight-medium);
    color: #1f2937;
}

.article-content strong {
    font-weight: var(--font-weight-semibold);
    color: #1f2937;
}

.article-content code {
    font-family: var(--font-mono);
    font-size: 0.9em;
    background-color: #f3f4f6;
    color: #e11d48;
    padding: 0.2em 0.4em;
    border-radius: 4px;
    font-weight: var(--font-weight-medium);
}

/* Quote styling */
.quote {
    font-size: var(--font-size-lg);
    font-style: italic;
    color: #4b5563;
    border-left: 4px solid #3b82f6;
    padding: 1.5rem 0 1.5rem 2rem;
    margin: 2rem 0;
    background: linear-gradient(90deg,
        rgba(59, 130, 246, 0.05) 0%,
        transparent 100%
    );
}

.quote p {
    margin: 0 0 1rem 0;
    font-size: inherit;
    color: inherit;
}

.quote cite {
    display: block;
    font-size: var(--font-size-sm);
    font-style: normal;
    font-weight: var(--font-weight-semibold);
    color: #6b7280;
    text-transform: uppercase;
    letter-spacing: var(--letter-spacing-wider);
}

.quote cite::before {
    content: '— ';
}

/* List styling */
.article-list {
    padding-left: 1.5rem;
    line-height: var(--line-height-relaxed);
}

.article-list li {
    margin-bottom: 0.5rem;
    color: #4b5563;
}

.article-list li::marker {
    color: #3b82f6;
    font-weight: var(--font-weight-bold);
}

/* Code blocks */
.article-content pre {
    background-color: #1f2937;
    color: #f9fafb;
    padding: 1.5rem;
    border-radius: 8px;
    overflow-x: auto;
    font-size: var(--font-size-sm);
    line-height: var(--line-height-normal);
    margin: 2rem 0;
}

.article-content pre code {
    background: none;
    color: inherit;
    padding: 0;
    font-size: inherit;
}

/* Article footer */
.article-footer {
    margin-top: 3rem;
    padding-top: 2rem;
    border-top: 1px solid #e5e7eb;
}

.tags {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
    justify-content: center;
}

.tag {
    background-color: #f3f4f6;
    color: #6b7280;
    padding: 0.25rem 0.75rem;
    border-radius: 9999px;
    font-size: var(--font-size-xs);
    font-weight: var(--font-weight-medium);
    text-transform: uppercase;
    letter-spacing: var(--letter-spacing-wider);
    transition: all 0.2s ease;
}

.tag:hover {
    background-color: #e5e7eb;
    color: #374151;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .article {
        padding: 1.5rem 1rem;
    }

    .article-header {
        margin-bottom: 2rem;
        padding-bottom: 1.5rem;
    }

    .article-meta {
        flex-direction: column;
        gap: 0.5rem;
    }

    .article-meta > *:not(:last-child)::after {
        display: none;
    }

    .quote {
        padding-left: 1rem;
        margin: 1.5rem 0;
    }
}
```

---

## 🏁 **Summary**

CSS Fonts provide comprehensive control over typography, enabling beautiful and readable text designs. Key takeaways:

### **Core Font Properties**
- **font-family** - Choose typefaces with proper fallback stacks
- **font-size** - Scale text appropriately with responsive units
- **font-weight** - Control text thickness from thin (100) to black (900)
- **font-style** - Apply normal, italic, or oblique styling
- **line-height** - Optimize vertical spacing for readability
- **letter-spacing** - Fine-tune character spacing (tracking)

### **Advanced Typography**
- **Custom Fonts** - Load web fonts efficiently with @font-face and font-display
- **Variable Fonts** - Use modern fonts with adjustable properties
- **Text Styling** - Apply transforms, decorations, and shadows
- **Responsive Typography** - Scale text smoothly across devices
- **Performance** - Optimize font loading for fast experiences

### **Best Practices**
- **Readability First** - Choose appropriate line heights and font sizes
- **Performance** - Use font-display: swap and preload critical fonts
- **Accessibility** - Ensure sufficient contrast and readable font choices
- **Consistency** - Establish typographic scales and systematic sizing
- **Fallbacks** - Always provide web-safe font fallbacks
- **Loading Strategy** - Implement progressive font loading techniques

### **Modern Features**
- **CSS Custom Properties** - Create flexible, themeable typography systems
- **clamp()** - Implement fluid typography that scales smoothly
- **Variable Fonts** - Use fonts with adjustable weight, width, and style axes
- **text-wrap: balance** - Improve title and heading layout
- **@font-face** - Load custom fonts with optimal performance

### **Typography Principles**
- **Hierarchy** - Use size, weight, and spacing to create clear information hierarchy
- **Contrast** - Combine different font weights and styles effectively
- **Spacing** - Apply consistent vertical rhythm and horizontal spacing
- **Scale** - Use mathematical ratios for harmonious font sizing
- **Context** - Adapt typography to content purpose and reading environment

### **Next Steps**
- Practice creating comprehensive typography systems
- Learn about OpenType features and font variations
- Master responsive typography techniques
- Study typographic design principles and hierarchy
- Explore performance optimization for web fonts
- Develop accessible typography practices

---

**[← Previous: Background](../07-Background/README.md)** | **[Next: Width & Height →](../09-Width-Height/README.md)**

---

*Master typography, master communication! 🔤*