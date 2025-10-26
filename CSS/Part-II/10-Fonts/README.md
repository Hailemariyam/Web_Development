# 🔤 CSS Fonts & Typography - Master Text Styling & Performance

## 📋 **Overview**
Typography is the art and science of arranging type to make written language legible, readable, and appealing. In CSS, font properties control every aspect of text appearance, from basic font selection to advanced typographic features. Mastering CSS fonts and typography is essential for creating professional, accessible, and visually compelling web experiences that communicate effectively across all devices and platforms.

### **Why Font Mastery Matters**
- **Readability & Accessibility** - Ensure content is accessible to all users
- **Brand Identity** - Express personality and establish visual consistency
- **User Experience** - Guide users through content with typographic hierarchy
- **Performance** - Optimize font loading for fast, efficient websites
- **Cross-Platform Consistency** - Reliable text rendering across devices
- **Professional Quality** - Achieve print-quality typography on the web

---

## 🎯 **Learning Objectives**

By the end of this section, you will:
- **Master Font Properties** - font-family, font-size, font-weight, font-style, and more
- **Implement Web Fonts** - Google Fonts, custom fonts, and optimization strategies
- **Create Typographic Hierarchy** - Establish clear content structure and flow
- **Optimize Font Performance** - Fast loading, efficient delivery, and fallback strategies
- **Ensure Accessibility** - Readable text for all users and assistive technologies
- **Build Responsive Typography** - Adaptive text that scales beautifully
- **Apply Advanced Techniques** - Variable fonts, font features, and modern typography
- **Debug Font Issues** - Troubleshoot rendering problems and browser differences

---

## 🔤 **Font Family Fundamentals**

### **1. Font Stack Strategy**

```css
/* Comprehensive font stacks */
.font-stacks {
    /* System font stack - Fast, native appearance */
    .system-fonts {
        font-family:
            system-ui,
            -apple-system,
            BlinkMacSystemFont,
            'Segoe UI',
            Roboto,
            'Helvetica Neue',
            Arial,
            'Noto Sans',
            sans-serif,
            'Apple Color Emoji',
            'Segoe UI Emoji',
            'Segoe UI Symbol',
            'Noto Color Emoji';
    }

    /* Serif font stack */
    .serif-fonts {
        font-family:
            Georgia,
            'Times New Roman',
            Times,
            'Liberation Serif',
            'Noto Serif',
            serif;
    }

    /* Monospace font stack */
    .monospace-fonts {
        font-family:
            'SF Mono',
            Monaco,
            'Cascadia Code',
            'Roboto Mono',
            Consolas,
            'Courier New',
            monospace;
    }

    /* Sans-serif font stack */
    .sans-serif-fonts {
        font-family:
            'Inter',
            'SF Pro Display',
            -apple-system,
            BlinkMacSystemFont,
            'Segoe UI',
            Roboto,
            'Helvetica Neue',
            Arial,
            sans-serif;
    }

    /* Custom brand font stack */
    .brand-fonts {
        font-family:
            'Brand Font',        /* Custom brand font */
            'Fallback Brand',    /* Close fallback */
            'Helvetica Neue',    /* System fallback */
            Arial,               /* Universal fallback */
            sans-serif;          /* Generic fallback */
    }
}

/* Font loading strategies */
.font-loading {
    /* Font display for custom fonts */
    @font-face {
        font-family: 'Custom Font';
        src: url('custom-font.woff2') format('woff2'),
             url('custom-font.woff') format('woff');
        font-display: swap; /* Show fallback immediately, swap when loaded */
        font-weight: 400;
        font-style: normal;
    }

    /* Preload critical fonts */
    /* <link rel="preload" href="critical-font.woff2" as="font" type="font/woff2" crossorigin> */

    /* Font loading classes */
    .font-loading-text {
        font-family: Arial, sans-serif; /* Fallback first */
        transition: font-family 0.3s ease;
    }

    /* When font loads, JavaScript adds this class */
    .fonts-loaded .font-loading-text {
        font-family: 'Custom Font', Arial, sans-serif;
    }
}

/* Responsive font families */
.responsive-fonts {
    .adaptive-font {
        /* Mobile: System fonts for performance */
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

        /* Desktop: Custom fonts when bandwidth allows */
        @media (min-width: 768px) {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        /* High-end devices: Premium typography */
        @media (min-width: 1200px) and (min-resolution: 2dppx) {
            font-family: 'Inter Display', 'Inter', sans-serif;
        }
    }
}

/* Font feature detection */
.font-features {
    /* Check for font support */
    @supports (font-variation-settings: normal) {
        .variable-font-text {
            font-family: 'Inter Variable', 'Inter', sans-serif;
            font-variation-settings: 'wght' 400, 'opsz' 16;
        }
    }

    @supports not (font-variation-settings: normal) {
        .variable-font-text {
            font-family: 'Inter', sans-serif;
            font-weight: 400;
        }
    }
}
```

### **2. Web Font Implementation**

```css
/* Google Fonts integration */
.google-fonts {
    /* Method 1: CSS import (not recommended for performance) */
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

    /* Method 2: HTML link (preferred) */
    /* <link rel="preconnect" href="https://fonts.googleapis.com">
       <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
       <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet"> */

    .google-font-text {
        font-family: 'Inter', sans-serif;
    }

    /* Optimized Google Fonts loading */
    .optimized-google-fonts {
        /* Subset for specific languages */
        /* https://fonts.googleapis.com/css2?family=Inter:wght@400;700&subset=latin */

        /* Variable font version */
        /* https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap */

        font-family: 'Inter', system-ui, sans-serif;
    }
}

/* Custom font implementation */
.custom-fonts {
    /* Modern @font-face declaration */
    @font-face {
        font-family: 'Brand Font';
        src: url('brand-font.woff2') format('woff2');
        font-weight: 400;
        font-style: normal;
        font-display: swap;
        unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
    }

    /* Multiple weights and styles */
    @font-face {
        font-family: 'Brand Font';
        src: url('brand-font-bold.woff2') format('woff2');
        font-weight: 700;
        font-style: normal;
        font-display: swap;
    }

    @font-face {
        font-family: 'Brand Font';
        src: url('brand-font-italic.woff2') format('woff2');
        font-weight: 400;
        font-style: italic;
        font-display: swap;
    }

    /* Variable font declaration */
    @font-face {
        font-family: 'Variable Font';
        src: url('variable-font.woff2') format('woff2-variations');
        font-weight: 100 900;
        font-style: normal;
        font-display: swap;
    }
}

/* Font loading optimization */
.font-optimization {
    /* Critical font subset */
    @font-face {
        font-family: 'Critical Font';
        src: url('critical-subset.woff2') format('woff2');
        font-display: block; /* Block for critical fonts */
        unicode-range: U+0020-007F; /* Basic Latin only */
    }

    /* Full font loaded later */
    @font-face {
        font-family: 'Full Font';
        src: url('full-font.woff2') format('woff2');
        font-display: swap;
        unicode-range: U+0000-FFFF;
    }

    /* Font loading states */
    .font-loading-states {
        /* Initial state */
        font-family: system-ui, sans-serif;

        /* Font loading */
        &.font-loading {
            /* Optional loading indicator */
            opacity: 0.8;
        }

        /* Font loaded */
        &.font-loaded {
            font-family: 'Custom Font', system-ui, sans-serif;
            opacity: 1;
            transition: opacity 0.3s ease;
        }

        /* Font failed to load */
        &.font-error {
            font-family: system-ui, sans-serif;
        }
    }
}
```

### **3. Font Display and Performance**

```css
/* Font display strategies */
.font-display-strategies {
    /* Auto: Browser chooses strategy */
    @font-face {
        font-family: 'Auto Font';
        src: url('font.woff2') format('woff2');
        font-display: auto;
    }

    /* Block: Short block, infinite swap */
    @font-face {
        font-family: 'Block Font';
        src: url('font.woff2') format('woff2');
        font-display: block;
    }

    /* Swap: Brief block, infinite swap */
    @font-face {
        font-family: 'Swap Font';
        src: url('font.woff2') format('woff2');
        font-display: swap; /* Most common choice */
    }

    /* Fallback: Very brief block, short swap */
    @font-face {
        font-family: 'Fallback Font';
        src: url('font.woff2') format('woff2');
        font-display: fallback;
    }

    /* Optional: No block, short swap */
    @font-face {
        font-family: 'Optional Font';
        src: url('font.woff2') format('woff2');
        font-display: optional; /* Best for performance */
    }
}

/* Performance monitoring */
.font-performance {
    /* Measure font loading */
    .measured-text {
        font-family: 'Measured Font', system-ui, sans-serif;

        /* Track with performance API */
        /* Performance.mark('font-start'); */
        /* Performance.measure('font-load', 'font-start'); */
    }

    /* Efficient font subsets */
    .subset-optimization {
        /* Load only needed characters */
        @font-face {
            font-family: 'Subset Font';
            src: url('font-latin.woff2') format('woff2');
            unicode-range: U+0020-007F; /* Basic Latin */
        }

        @font-face {
            font-family: 'Subset Font';
            src: url('font-extended.woff2') format('woff2');
            unicode-range: U+0080-00FF; /* Latin Extended */
        }
    }
}
```

---

## 📏 **Font Size & Scaling**

### **1. Font Size Systems**

```css
/* Systematic font sizing */
.font-size-system {
    /* Base font size */
    :root {
        --font-size-base: 16px;

        /* Modular scale (1.25 ratio) */
        --font-size-xs: 0.64rem;   /* 10.24px */
        --font-size-sm: 0.8rem;    /* 12.8px */
        --font-size-md: 1rem;      /* 16px */
        --font-size-lg: 1.25rem;   /* 20px */
        --font-size-xl: 1.563rem;  /* 25px */
        --font-size-2xl: 1.953rem; /* 31.25px */
        --font-size-3xl: 2.441rem; /* 39px */
        --font-size-4xl: 3.052rem; /* 48.83px */
        --font-size-5xl: 3.815rem; /* 61px */

        /* Semantic sizing */
        --font-size-body: var(--font-size-md);
        --font-size-caption: var(--font-size-sm);
        --font-size-h6: var(--font-size-md);
        --font-size-h5: var(--font-size-lg);
        --font-size-h4: var(--font-size-xl);
        --font-size-h3: var(--font-size-2xl);
        --font-size-h2: var(--font-size-3xl);
        --font-size-h1: var(--font-size-4xl);
        --font-size-display: var(--font-size-5xl);
    }

    /* Apply systematic sizing */
    body { font-size: var(--font-size-body); }
    h1 { font-size: var(--font-size-h1); }
    h2 { font-size: var(--font-size-h2); }
    h3 { font-size: var(--font-size-h3); }
    h4 { font-size: var(--font-size-h4); }
    h5 { font-size: var(--font-size-h5); }
    h6 { font-size: var(--font-size-h6); }
    .caption { font-size: var(--font-size-caption); }
    .display { font-size: var(--font-size-display); }
}

/* Responsive font sizing */
.responsive-font-sizes {
    /* Fluid typography */
    .fluid-text {
        /* Mobile: 16px, Desktop: 20px */
        font-size: clamp(1rem, 2vw + 0.5rem, 1.25rem);

        /* More aggressive scaling */
        font-size: clamp(1rem, 4vw, 2rem);

        /* With minimum and maximum limits */
        font-size: clamp(14px, 2.5vw, 24px);
    }

    /* Breakpoint-based scaling */
    .breakpoint-scaling {
        font-size: 1rem;

        @media (min-width: 480px) {
            font-size: 1.125rem;
        }

        @media (min-width: 768px) {
            font-size: 1.25rem;
        }

        @media (min-width: 1024px) {
            font-size: 1.375rem;
        }

        @media (min-width: 1200px) {
            font-size: 1.5rem;
        }
    }

    /* Container query sizing */
    .container-responsive {
        container-type: inline-size;

        .text {
            font-size: 1rem;

            @container (min-width: 300px) {
                font-size: 1.125rem;
            }

            @container (min-width: 500px) {
                font-size: 1.25rem;
            }

            @container (min-width: 700px) {
                font-size: 1.375rem;
            }
        }
    }
}

/* Advanced font sizing */
.advanced-font-sizing {
    /* Optical sizing adjustment */
    .optical-sizing {
        font-size: 72px;
        font-optical-sizing: auto; /* Adjust for better legibility at size */
    }

    /* Variable font sizing */
    .variable-font-sizing {
        font-family: 'Inter Variable', sans-serif;
        font-size: 1.5rem;

        /* Adjust optical size axis */
        font-variation-settings: 'opsz' 24;

        /* Responsive optical sizing */
        @media (min-width: 768px) {
            font-size: 2rem;
            font-variation-settings: 'opsz' 32;
        }
    }

    /* Contextual sizing */
    .contextual-sizing {
        /* Reading text */
        .body-text {
            font-size: 1.125rem;
            line-height: 1.6;
        }

        /* UI text */
        .ui-text {
            font-size: 0.875rem;
            line-height: 1.4;
        }

        /* Code text */
        .code-text {
            font-size: 0.9em; /* Relative to parent */
            font-family: 'SF Mono', monospace;
        }

        /* Caption text */
        .caption-text {
            font-size: 0.8rem;
            color: #6b7280;
        }
    }
}
```

### **2. Accessibility Considerations**

```css
/* Accessible font sizing */
.accessible-fonts {
    /* Respect user preferences */
    @media (prefers-reduced-motion: reduce) {
        * {
            /* Remove font size animations */
            transition: none !important;
        }
    }

    /* Large text preferences */
    .large-text-support {
        font-size: 1rem;

        /* Scale with user's browser settings */
        @media (min-resolution: 2dppx) {
            /* Ensure readability on high DPI */
            font-size: 1.125rem;
        }
    }

    /* Minimum touch target sizes */
    .touch-targets {
        font-size: 1rem;
        padding: 12px 16px; /* 44px minimum touch target */
        line-height: 1.4;

        /* Ensure adequate spacing */
        margin: 8px 0;
    }

    /* Color contrast with font sizes */
    .contrast-aware {
        /* Smaller text needs higher contrast */
        &.small-text {
            font-size: 0.875rem;
            color: #1a1a1a; /* Higher contrast */
        }

        /* Larger text can have lower contrast */
        &.large-text {
            font-size: 1.5rem;
            color: #4a4a4a; /* Lower contrast acceptable */
        }
    }

    /* Focus indicators */
    .focus-typography {
        &:focus {
            outline: 2px solid #005fcc;
            outline-offset: 2px;

            /* Ensure text remains readable */
            background: rgba(0, 95, 204, 0.1);
        }
    }
}
```

---

## ⚖️ **Font Weight & Style**

### **1. Font Weight Management**

```css
/* Font weight system */
.font-weight-system {
    /* Numeric font weights */
    .weight-100 { font-weight: 100; } /* Thin */
    .weight-200 { font-weight: 200; } /* Extra Light */
    .weight-300 { font-weight: 300; } /* Light */
    .weight-400 { font-weight: 400; } /* Normal/Regular */
    .weight-500 { font-weight: 500; } /* Medium */
    .weight-600 { font-weight: 600; } /* Semi Bold */
    .weight-700 { font-weight: 700; } /* Bold */
    .weight-800 { font-weight: 800; } /* Extra Bold */
    .weight-900 { font-weight: 900; } /* Black */

    /* Keyword font weights */
    .weight-normal { font-weight: normal; }    /* 400 */
    .weight-bold { font-weight: bold; }        /* 700 */
    .weight-bolder { font-weight: bolder; }    /* Relative to parent */
    .weight-lighter { font-weight: lighter; }  /* Relative to parent */

    /* Semantic font weights */
    :root {
        --font-weight-light: 300;
        --font-weight-normal: 400;
        --font-weight-medium: 500;
        --font-weight-semibold: 600;
        --font-weight-bold: 700;
        --font-weight-extrabold: 800;
    }

    .semantic-weights {
        .body-text { font-weight: var(--font-weight-normal); }
        .emphasis { font-weight: var(--font-weight-medium); }
        .strong { font-weight: var(--font-weight-semibold); }
        .heading { font-weight: var(--font-weight-bold); }
        .display { font-weight: var(--font-weight-extrabold); }
    }
}

/* Variable font weights */
.variable-font-weights {
    /* Variable font with weight axis */
    .variable-weight {
        font-family: 'Inter Variable', sans-serif;
        font-variation-settings: 'wght' 400;
        transition: font-variation-settings 0.3s ease;

        &:hover {
            font-variation-settings: 'wght' 600;
        }
    }

    /* Responsive font weights */
    .responsive-weight {
        font-weight: 400;

        @media (min-width: 768px) {
            font-weight: 500; /* Slightly bolder on larger screens */
        }

        @media (min-width: 1200px) {
            font-weight: 600; /* Even bolder on desktop */
        }
    }

    /* Contextual font weights */
    .contextual-weights {
        /* Navigation */
        .nav-link {
            font-weight: 500;

            &.active {
                font-weight: 600;
            }
        }

        /* Buttons */
        .button {
            font-weight: 600;

            &.primary {
                font-weight: 700;
            }
        }

        /* Headings */
        h1 { font-weight: 800; }
        h2 { font-weight: 700; }
        h3 { font-weight: 600; }
        h4, h5, h6 { font-weight: 500; }
    }
}

/* Performance-optimized weights */
.optimized-weights {
    /* Load only needed weights */
    @font-face {
        font-family: 'Optimized Font';
        src: url('font-400.woff2') format('woff2');
        font-weight: 400;
        font-display: swap;
    }

    @font-face {
        font-family: 'Optimized Font';
        src: url('font-600.woff2') format('woff2');
        font-weight: 600;
        font-display: swap;
    }

    /* Use weights efficiently */
    .efficient-weights {
        font-family: 'Optimized Font', sans-serif;
        font-weight: 400; /* Default */

        &.emphasis {
            font-weight: 600; /* Only other loaded weight */
        }

        /* Avoid weights that aren't loaded */
        /* font-weight: 500; /* Would cause font synthesis */
    }
}
```

### **2. Font Style Properties**

```css
/* Font style management */
.font-styles {
    /* Basic font styles */
    .style-normal { font-style: normal; }
    .style-italic { font-style: italic; }
    .style-oblique { font-style: oblique; }
    .style-oblique-angle { font-style: oblique 14deg; }

    /* Contextual italic usage */
    .contextual-italics {
        /* Emphasis */
        em, .emphasis {
            font-style: italic;
            font-weight: inherit; /* Maintain weight */
        }

        /* Citations */
        cite, .citation {
            font-style: italic;
            color: #6b7280;
        }

        /* Foreign words */
        .foreign {
            font-style: italic;
        }

        /* Mathematical variables */
        .math-var {
            font-style: italic;
            font-family: 'Times New Roman', serif;
        }
    }

    /* Variable font styles */
    .variable-styles {
        font-family: 'Variable Font', sans-serif;
        font-variation-settings: 'ital' 0;

        &.italic {
            font-variation-settings: 'ital' 1;
        }

        /* Slant axis control */
        &.slanted {
            font-variation-settings: 'slnt' -10;
        }
    }
}

/* Font stretch property */
.font-stretch {
    /* Font stretch values */
    .stretch-ultra-condensed { font-stretch: ultra-condensed; } /* 50% */
    .stretch-extra-condensed { font-stretch: extra-condensed; } /* 62.5% */
    .stretch-condensed { font-stretch: condensed; }             /* 75% */
    .stretch-semi-condensed { font-stretch: semi-condensed; }   /* 87.5% */
    .stretch-normal { font-stretch: normal; }                   /* 100% */
    .stretch-semi-expanded { font-stretch: semi-expanded; }     /* 112.5% */
    .stretch-expanded { font-stretch: expanded; }               /* 125% */
    .stretch-extra-expanded { font-stretch: extra-expanded; }   /* 150% */
    .stretch-ultra-expanded { font-stretch: ultra-expanded; }   /* 200% */

    /* Percentage values */
    .stretch-percentage {
        font-stretch: 75%;   /* Condensed */
        font-stretch: 100%;  /* Normal */
        font-stretch: 125%;  /* Expanded */
    }

    /* Variable font stretch */
    .variable-stretch {
        font-family: 'Variable Font', sans-serif;
        font-variation-settings: 'wdth' 100;

        &.condensed {
            font-variation-settings: 'wdth' 75;
        }

        &.expanded {
            font-variation-settings: 'wdth' 125;
        }
    }

    /* Responsive stretch */
    .responsive-stretch {
        font-stretch: condensed;

        @media (min-width: 768px) {
            font-stretch: normal;
        }

        @media (min-width: 1200px) {
            font-stretch: expanded;
        }
    }
}
```

---

## 📐 **Line Height & Spacing**

### **1. Line Height Systems**

```css
/* Line height fundamentals */
.line-height-system {
    /* Unitless line heights (recommended) */
    :root {
        --line-height-tight: 1.2;
        --line-height-snug: 1.3;
        --line-height-normal: 1.5;
        --line-height-relaxed: 1.6;
        --line-height-loose: 1.8;
    }

    /* Apply systematic line heights */
    .text-tight { line-height: var(--line-height-tight); }
    .text-snug { line-height: var(--line-height-snug); }
    .text-normal { line-height: var(--line-height-normal); }
    .text-relaxed { line-height: var(--line-height-relaxed); }
    .text-loose { line-height: var(--line-height-loose); }

    /* Contextual line heights */
    h1, h2, h3 { line-height: var(--line-height-tight); }  /* Headings */
    p { line-height: var(--line-height-normal); }          /* Body text */
    .lead { line-height: var(--line-height-relaxed); }     /* Lead paragraphs */
    .caption { line-height: var(--line-height-snug); }     /* Captions */
    pre, code { line-height: var(--line-height-snug); }    /* Code */
}

/* Responsive line heights */
.responsive-line-height {
    .adaptive-line-height {
        line-height: 1.4; /* Tighter on mobile */

        @media (min-width: 768px) {
            line-height: 1.6; /* More spacious on desktop */
        }
    }

    /* Reading-optimized line heights */
    .reading-text {
        font-size: 1.125rem;
        line-height: 1.7; /* Optimal for reading */
        max-width: 65ch; /* Optimal line length */

        @media (max-width: 767px) {
            font-size: 1rem;
            line-height: 1.6; /* Adjust for smaller screens */
        }
    }
}

/* Advanced line height techniques */
.advanced-line-height {
    /* Baseline alignment */
    .baseline-aligned {
        line-height: 1.5;

        /* Align to baseline grid */
        margin-bottom: 1.5rem; /* Match line height */

        /* For mixed font sizes */
        &.large-text {
            font-size: 1.5rem;
            line-height: 1; /* Adjust to maintain grid */
            margin-bottom: 1.5rem;
        }
    }

    /* Leading trim (future CSS) */
    .leading-trim {
        leading-trim: both; /* Remove extra space above and below */
        text-edge: cap alphabetic; /* Precise text boundaries */
    }

    /* Optical line height adjustment */
    .optical-line-height {
        font-size: 3rem;
        line-height: 0.9; /* Tighter for large text */

        /* Adjust for font characteristics */
        &.serif-font {
            line-height: 1.1; /* Serif fonts need more space */
        }

        &.condensed-font {
            line-height: 1.2; /* Condensed fonts need more space */
        }
    }
}
```

### **2. Letter and Word Spacing**

```css
/* Letter spacing (tracking) */
.letter-spacing {
    /* System letter spacing */
    :root {
        --letter-spacing-tight: -0.05em;
        --letter-spacing-normal: 0;
        --letter-spacing-wide: 0.1em;
        --letter-spacing-wider: 0.2em;
        --letter-spacing-widest: 0.3em;
    }

    /* Apply letter spacing */
    .tracking-tight { letter-spacing: var(--letter-spacing-tight); }
    .tracking-normal { letter-spacing: var(--letter-spacing-normal); }
    .tracking-wide { letter-spacing: var(--letter-spacing-wide); }
    .tracking-wider { letter-spacing: var(--letter-spacing-wider); }
    .tracking-widest { letter-spacing: var(--letter-spacing-widest); }

    /* Contextual letter spacing */
    .contextual-tracking {
        /* Headings */
        h1 { letter-spacing: -0.02em; } /* Slight tightening */
        h2 { letter-spacing: -0.01em; }

        /* All caps */
        .uppercase {
            text-transform: uppercase;
            letter-spacing: 0.1em; /* Wider for readability */
        }

        /* Small caps */
        .small-caps {
            font-variant: small-caps;
            letter-spacing: 0.05em;
        }

        /* Buttons */
        .button {
            letter-spacing: 0.025em; /* Slight spacing for UI */
            text-transform: uppercase;
        }

        /* Monospace */
        code, pre {
            letter-spacing: 0; /* Keep tight for code */
        }
    }

    /* Responsive letter spacing */
    .responsive-tracking {
        letter-spacing: 0;

        @media (min-width: 768px) {
            letter-spacing: 0.01em; /* Slightly wider on desktop */
        }

        @media (min-width: 1200px) {
            letter-spacing: 0.02em; /* Even wider on large screens */
        }
    }
}

/* Word spacing */
.word-spacing {
    /* Basic word spacing */
    .word-spacing-normal { word-spacing: normal; }
    .word-spacing-tight { word-spacing: -0.1em; }
    .word-spacing-wide { word-spacing: 0.2em; }

    /* Justified text word spacing */
    .justified-text {
        text-align: justify;
        word-spacing: 0.1em; /* Help with spacing in justified text */
        hyphens: auto; /* Enable hyphenation */
    }

    /* Multi-language support */
    .multi-language {
        /* Different languages may need different spacing */
        &:lang(de) {
            word-spacing: 0.05em; /* German compound words */
        }

        &:lang(fr) {
            word-spacing: 0.02em; /* French spacing conventions */
        }
    }
}

/* Text indentation */
.text-indentation {
    /* Paragraph indentation */
    .indented-paragraphs {
        p + p {
            text-indent: 2em; /* Indent following paragraphs */
            margin-top: 0;
        }
    }

    /* Hanging indentation */
    .hanging-indent {
        text-indent: -2em;
        padding-left: 2em;
    }

    /* List indentation */
    .custom-list-indent {
        padding-left: 1.5em;
        text-indent: -1.5em;
    }
}
```

---

## 🎨 **Advanced Typography Features**

### **1. OpenType Features**

```css
/* OpenType font features */
.opentype-features {
    /* Common ligatures */
    .ligatures {
        font-feature-settings: 'liga' 1; /* Standard ligatures */
        font-feature-settings: 'dlig' 1; /* Discretionary ligatures */
        font-feature-settings: 'clig' 1; /* Contextual ligatures */

        /* CSS font-variant shorthand */
        font-variant-ligatures: common-ligatures discretionary-ligatures;
    }

    /* Number formatting */
    .number-formatting {
        /* Old-style numerals */
        font-feature-settings: 'onum' 1;
        font-variant-numeric: oldstyle-nums;

        /* Tabular numerals */
        font-feature-settings: 'tnum' 1;
        font-variant-numeric: tabular-nums;

        /* Proportional numerals */
        font-feature-settings: 'pnum' 1;
        font-variant-numeric: proportional-nums;

        /* Lining numerals */
        font-feature-settings: 'lnum' 1;
        font-variant-numeric: lining-nums;
    }

    /* Small caps */
    .small-caps {
        font-feature-settings: 'smcp' 1;
        font-variant-caps: small-caps;

        /* Petite caps */
        font-feature-settings: 'pcap' 1;
        font-variant-caps: petite-caps;
    }

    /* Stylistic sets */
    .stylistic-sets {
        font-feature-settings: 'ss01' 1; /* Stylistic set 1 */
        font-feature-settings: 'ss02' 1; /* Stylistic set 2 */

        /* Character variants */
        font-feature-settings: 'cv01' 1; /* Character variant 1 */
    }

    /* Contextual alternates */
    .contextual-alternates {
        font-feature-settings: 'calt' 1; /* Contextual alternates */
        font-feature-settings: 'rclt' 1; /* Required contextual alternates */
    }

    /* Fractions */
    .fractions {
        font-feature-settings: 'frac' 1; /* Automatic fractions */
        font-variant-numeric: diagonal-fractions;
    }

    /* Ordinals */
    .ordinals {
        font-feature-settings: 'ordn' 1; /* 1st, 2nd, 3rd, etc. */
        font-variant-numeric: ordinal;
    }

    /* Swash characters */
    .swash {
        font-feature-settings: 'swsh' 1; /* Swash */
        font-feature-settings: 'cswh' 1; /* Contextual swash */
    }
}

/* Practical OpenType usage */
.practical-opentype {
    /* Data tables */
    .data-table {
        font-variant-numeric: tabular-nums; /* Aligned numbers */
        font-feature-settings: 'tnum' 1;
    }

    /* Code contexts */
    .code-context {
        font-feature-settings: 'calt' 0; /* Disable contextual alternates */
        font-variant-ligatures: none; /* Disable ligatures in code */
    }

    /* Reading text */
    .reading-text {
        font-variant-ligatures: common-ligatures;
        font-variant-numeric: oldstyle-nums;
        font-feature-settings: 'kern' 1; /* Enable kerning */
    }

    /* Brand headings */
    .brand-heading {
        font-feature-settings: 'ss01' 1, 'swsh' 1; /* Stylistic features */
        font-variant-caps: small-caps;
    }
}
```

### **2. Variable Fonts**

```css
/* Variable font implementation */
.variable-fonts {
    /* Variable font declaration */
    @font-face {
        font-family: 'Variable Font';
        src: url('variable-font.woff2') format('woff2-variations');
        font-weight: 100 900;
        font-style: normal;
        font-display: swap;
    }

    /* Weight axis */
    .variable-weight {
        font-family: 'Variable Font', sans-serif;
        font-variation-settings: 'wght' 400;

        &:hover {
            font-variation-settings: 'wght' 600;
        }
    }

    /* Width axis */
    .variable-width {
        font-variation-settings: 'wdth' 100;

        /* Responsive width */
        @media (max-width: 480px) {
            font-variation-settings: 'wdth' 75; /* Condensed on mobile */
        }
    }

    /* Optical size axis */
    .variable-optical-size {
        font-size: 12px;
        font-variation-settings: 'opsz' 12; /* Match optical size to font size */

        @media (min-width: 768px) {
            font-size: 16px;
            font-variation-settings: 'opsz' 16;
        }
    }

    /* Slant axis */
    .variable-slant {
        font-variation-settings: 'slnt' 0;

        &.italic {
            font-variation-settings: 'slnt' -10;
        }
    }

    /* Grade axis */
    .variable-grade {
        font-variation-settings: 'GRAD' 0;

        /* Adjust for different backgrounds */
        &.on-dark {
            font-variation-settings: 'GRAD' 150; /* Heavier on dark */
        }
    }

    /* Multiple axes */
    .variable-multiple {
        font-variation-settings:
            'wght' 400,
            'wdth' 100,
            'opsz' 16,
            'GRAD' 0;

        &:hover {
            font-variation-settings:
                'wght' 500,
                'wdth' 110,
                'opsz' 16,
                'GRAD' 50;
        }
    }
}

/* Variable font animations */
.variable-font-animations {
    /* Breathing text effect */
    .breathing-text {
        font-variation-settings: 'wght' 400;
        animation: breathe 3s ease-in-out infinite alternate;
    }

    @keyframes breathe {
        to {
            font-variation-settings: 'wght' 700;
        }
    }

    /* Width animation */
    .expanding-text {
        font-variation-settings: 'wdth' 75;
        transition: font-variation-settings 0.3s ease;

        &:hover {
            font-variation-settings: 'wdth' 125;
        }
    }

    /* Scroll-triggered weight */
    .scroll-weight {
        font-variation-settings: 'wght' 300;

        /* JavaScript adds this class based on scroll */
        &.scrolled {
            font-variation-settings: 'wght' 700;
            transition: font-variation-settings 0.5s ease;
        }
    }
}
```

### **3. Text Effects and Decorations**

```css
/* Text decorations */
.text-decorations {
    /* Underline styles */
    .underline-styles {
        text-decoration: underline;
        text-decoration-color: #3b82f6;
        text-decoration-style: solid;
        text-decoration-thickness: 2px;
        text-underline-offset: 4px;

        /* Wavy underline */
        &.wavy {
            text-decoration-style: wavy;
            text-decoration-color: #ef4444;
        }

        /* Dotted underline */
        &.dotted {
            text-decoration-style: dotted;
            text-decoration-thickness: 3px;
        }

        /* Double underline */
        &.double {
            text-decoration-style: double;
            text-decoration-thickness: 4px;
        }
    }

    /* Overline and line-through */
    .other-decorations {
        /* Overline */
        &.overline {
            text-decoration: overline;
            text-decoration-color: #10b981;
        }

        /* Strike-through */
        &.strikethrough {
            text-decoration: line-through;
            text-decoration-color: #ef4444;
        }

        /* Multiple decorations */
        &.multiple {
            text-decoration: underline overline;
            text-decoration-color: #8b5cf6;
        }
    }

    /* Custom underlines with borders */
    .custom-underlines {
        position: relative;
        text-decoration: none;

        &::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            right: 0;
            height: 2px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        &:hover::after {
            transform: scaleX(1);
        }
    }
}

/* Text shadows and effects */
.text-effects {
    /* Basic text shadow */
    .basic-shadow {
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    }

    /* Multiple shadows */
    .multiple-shadows {
        text-shadow:
            1px 1px 2px rgba(0, 0, 0, 0.3),
            3px 3px 6px rgba(0, 0, 0, 0.2),
            5px 5px 10px rgba(0, 0, 0, 0.1);
    }

    /* Glow effect */
    .glow-effect {
        color: white;
        text-shadow:
            0 0 5px #3b82f6,
            0 0 10px #3b82f6,
            0 0 15px #3b82f6;
    }

    /* Embossed effect */
    .embossed {
        color: #f0f0f0;
        text-shadow:
            1px 1px 0px #ccc,
            2px 2px 0px #c9c9c9,
            3px 3px 0px #bbb,
            4px 4px 0px #b9b9b9,
            5px 5px 0px #aaa,
            6px 6px 1px rgba(0,0,0,.1),
            0 0 5px rgba(0,0,0,.1);
    }

    /* Outline text */
    .outline-text {
        color: transparent;
        -webkit-text-stroke: 2px #3b82f6;
        text-stroke: 2px #3b82f6;
    }

    /* Gradient text */
    .gradient-text {
        background: linear-gradient(45deg, #3b82f6, #8b5cf6);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
        color: transparent;
    }
}
```

---

## 🏁 **Summary and Best Practices**

### **Font Mastery Checklist**
- [ ] **Font Loading** - Implement efficient web font strategies
- [ ] **Typography Scale** - Create systematic font sizing and spacing
- [ ] **Accessibility** - Ensure readable text for all users
- [ ] **Performance** - Optimize font delivery and rendering
- [ ] **Responsive Design** - Adapt typography for all screen sizes
- [ ] **Brand Consistency** - Maintain typographic identity across platforms
- [ ] **Advanced Features** - Leverage OpenType and variable fonts
- [ ] **Cross-Browser Support** - Test typography across all browsers

### **Key Principles**
1. **Readability First** - Prioritize legibility over stylistic choices
2. **Performance Matters** - Optimize font loading and minimize requests
3. **Accessibility Always** - Ensure sufficient contrast and readable sizes
4. **Systematic Approach** - Use consistent scaling and spacing systems
5. **Progressive Enhancement** - Start with system fonts, enhance with custom fonts
6. **Test Thoroughly** - Verify typography across devices and browsers
7. **Brand Alignment** - Choose fonts that support your brand message

### **Advanced Techniques to Explore**
- **Variable Fonts** - Dynamic typography with multiple axes
- **Font Loading API** - Programmatic font management
- **CSS Subgrid** - Advanced typographic layouts
- **CSS Containment** - Performance optimization for typography
- **Web Font Optimization** - Subsetting, compression, and delivery
- **Typography Animation** - Motion design with text

---

**Master typography to create beautiful, accessible, and performant text experiences! 🔤**

---

**[← Previous: Background](../09-Background/README.md)** | **[Next: Width & Height →](../05-Width-Height/README.md)**

---

*Type with purpose and precision! ✍️*