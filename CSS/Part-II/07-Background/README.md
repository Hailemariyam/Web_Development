# 🖼️ CSS Background - Mastering Background Properties and Effects

## 📋 **Learning Overview**
CSS Background properties are essential for creating visually appealing and professional web designs. From simple solid colors to complex multi-layered backgrounds with gradients, images, and animations, mastering background properties enables you to create stunning visual effects and enhance user experience. This lesson covers all background properties, modern techniques, and best practices.

### **Why Background Properties Matter**
- **Visual Appeal** - Create stunning visual designs and brand experiences
- **User Experience** - Guide attention and improve interface usability
- **Performance** - Optimize background images and effects for fast loading
- **Responsive Design** - Adapt backgrounds for different screen sizes and devices
- **Modern Techniques** - Use cutting-edge CSS features for advanced effects

---

## 🎯 **Learning Objectives**

By the end of this lesson, you will:
- **Master All Background Properties** - Use background-color, image, size, position, and more
- **Create Advanced Gradients** - Build linear, radial, and conic gradients with multiple stops
- **Implement Multi-Layer Backgrounds** - Combine multiple background images and effects
- **Optimize Background Performance** - Use efficient background techniques for fast loading
- **Build Responsive Backgrounds** - Create backgrounds that adapt to different screen sizes
- **Apply Modern Effects** - Use backdrop-filter, blend modes, and advanced techniques

---

## 🎨 **Background Color**

Background color is the foundation of background styling:

### **1. Basic Background Colors**

```css
/* Solid background colors */
.basic-colors {
    background-color: #3b82f6;      /* Hex color */
    background-color: rgb(59, 130, 246); /* RGB color */
    background-color: hsl(217, 91%, 60%); /* HSL color */
    background-color: blue;         /* Named color */
    background-color: transparent;  /* Transparent background */
}

/* Background color with opacity */
.transparent-colors {
    background-color: rgba(59, 130, 246, 0.5); /* 50% transparent blue */
    background-color: hsla(217, 91%, 60%, 0.3); /* 30% transparent blue */
}

/* CSS custom properties for background colors */
:root {
    --primary-bg: #3b82f6;
    --secondary-bg: #10b981;
    --accent-bg: #f59e0b;
    --neutral-bg: #f8fafc;
    --dark-bg: #1f2937;
}

.themed-backgrounds {
    background-color: var(--primary-bg);
}

/* Dynamic background colors */
.theme-light {
    --bg-primary: #ffffff;
    --bg-secondary: #f8fafc;
    --bg-accent: #f1f5f9;
}

.theme-dark {
    --bg-primary: #1f2937;
    --bg-secondary: #374151;
    --bg-accent: #4b5563;
}

.adaptive-background {
    background-color: var(--bg-primary);
    transition: background-color 0.3s ease;
}
```

### **2. Background Color Patterns**

```css
/* Semantic background colors */
.semantic-backgrounds {
    /* Status colors */
    background-color: #dcfce7;      /* Success light */
    background-color: #fef3c7;      /* Warning light */
    background-color: #fee2e2;      /* Error light */
    background-color: #dbeafe;      /* Info light */
}

.status-success {
    background-color: rgba(16, 185, 129, 0.1);
    border: 1px solid rgba(16, 185, 129, 0.3);
    color: #065f46;
}

.status-warning {
    background-color: rgba(245, 158, 11, 0.1);
    border: 1px solid rgba(245, 158, 11, 0.3);
    color: #92400e;
}

.status-error {
    background-color: rgba(239, 68, 68, 0.1);
    border: 1px solid rgba(239, 68, 68, 0.3);
    color: #991b1b;
}

/* Contextual backgrounds */
.hero-section {
    background-color: #1e40af;      /* Deep blue for hero sections */
}

.content-section {
    background-color: #ffffff;      /* White for content sections */
}

.sidebar {
    background-color: #f8fafc;      /* Light gray for sidebars */
}

.footer {
    background-color: #374151;      /* Dark gray for footers */
}
```

---

## 🖼️ **Background Images**

Background images add visual interest and branding to elements:

### **1. Basic Background Images**

```css
/* Basic background image */
.background-image {
    background-image: url('path/to/image.jpg');
    background-repeat: no-repeat;   /* Don't repeat the image */
    background-size: cover;         /* Cover entire element */
    background-position: center;    /* Center the image */
}

/* Multiple background images */
.multiple-backgrounds {
    background-image:
        url('overlay.png'),         /* Top layer */
        url('main-image.jpg');      /* Bottom layer */
    background-position:
        top left,                   /* Overlay position */
        center center;              /* Main image position */
    background-repeat:
        no-repeat,                  /* Don't repeat overlay */
        no-repeat;                  /* Don't repeat main image */
    background-size:
        100% 50px,                  /* Overlay size */
        cover;                      /* Main image size */
}

/* Background image with fallback color */
.image-with-fallback {
    background-color: #3b82f6;      /* Fallback color */
    background-image: url('hero-bg.jpg');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}
```

### **2. Background Repeat Patterns**

```css
/* Background repeat options */
.repeat-patterns {
    background-image: url('pattern.png');

    /* Repeat options */
    background-repeat: repeat;      /* Default - repeat both directions */
    background-repeat: repeat-x;    /* Repeat horizontally only */
    background-repeat: repeat-y;    /* Repeat vertically only */
    background-repeat: no-repeat;   /* Don't repeat */
    background-repeat: space;       /* Repeat with spacing to avoid clipping */
    background-repeat: round;       /* Repeat and stretch to avoid clipping */
}

/* Pattern backgrounds */
.pattern-background {
    background-image: url('data:image/svg+xml,<svg width="40" height="40" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse"><path d="M 40 0 L 0 0 0 40" fill="none" stroke="%23e5e7eb" stroke-width="1"/></pattern></defs><rect width="100%" height="100%" fill="url(%23grid)"/></svg>');
    background-repeat: repeat;
}

/* Texture backgrounds */
.texture-background {
    background-image: url('paper-texture.jpg');
    background-repeat: repeat;
    background-size: 200px 200px;
}
```

### **3. Background Size Control**

```css
/* Background size options */
.size-control {
    background-image: url('image.jpg');

    /* Size options */
    background-size: auto;          /* Original size */
    background-size: cover;         /* Cover entire element, may crop */
    background-size: contain;       /* Fit entirely within element */
    background-size: 100% 100%;     /* Stretch to fill exactly */
    background-size: 50% auto;      /* 50% width, proportional height */
    background-size: 300px 200px;   /* Specific dimensions */
}

/* Responsive background sizing */
.responsive-background {
    background-image: url('hero-image.jpg');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

@media (max-width: 768px) {
    .responsive-background {
        background-size: contain;    /* Show full image on mobile */
        background-position: top;
    }
}

/* High-DPI background images */
.retina-background {
    background-image: url('image-1x.jpg');
}

@media (min-resolution: 2dppx) {
    .retina-background {
        background-image: url('image-2x.jpg');
        background-size: contain;
    }
}
```

### **4. Background Position**

```css
/* Background position options */
.position-control {
    background-image: url('image.jpg');
    background-repeat: no-repeat;

    /* Keyword positions */
    background-position: center;        /* Center both axes */
    background-position: top;           /* Top center */
    background-position: bottom;        /* Bottom center */
    background-position: left;          /* Left center */
    background-position: right;         /* Right center */
    background-position: top left;      /* Top left corner */
    background-position: top right;     /* Top right corner */
    background-position: bottom left;   /* Bottom left corner */
    background-position: bottom right;  /* Bottom right corner */

    /* Percentage positions */
    background-position: 50% 50%;       /* Center (same as 'center') */
    background-position: 0% 0%;         /* Top left (same as 'top left') */
    background-position: 100% 100%;     /* Bottom right */
    background-position: 25% 75%;       /* 25% from left, 75% from top */

    /* Pixel positions */
    background-position: 20px 30px;     /* 20px from left, 30px from top */
    background-position: -10px 0;       /* Negative values for cropping */

    /* Mixed units */
    background-position: left 20px top 30px; /* 20px from left edge, 30px from top */
}

/* Focal point positioning */
.hero-with-focal-point {
    background-image: url('portrait.jpg');
    background-size: cover;
    background-position: 70% 30%;       /* Focus on subject's face */
    background-repeat: no-repeat;
}

/* Parallax-style positioning */
.parallax-background {
    background-image: url('landscape.jpg');
    background-size: 120% auto;         /* Larger than container */
    background-position: center top;
    background-repeat: no-repeat;
    background-attachment: fixed;       /* Fixed attachment for parallax */
}
```

---

## 🌈 **Background Gradients**

Gradients create smooth color transitions and modern visual effects:

### **1. Linear Gradients**

```css
/* Basic linear gradients */
.linear-gradients {
    /* Simple two-color gradient */
    background: linear-gradient(to right, #3b82f6, #8b5cf6);

    /* Diagonal gradient */
    background: linear-gradient(45deg, #ff6b6b, #4ecdc4);

    /* Vertical gradient */
    background: linear-gradient(to bottom, #667eea, #764ba2);

    /* Multiple color stops */
    background: linear-gradient(90deg,
        #ff9a9e 0%,
        #fecfef 50%,
        #fecfef 100%
    );
}

/* Advanced linear gradients */
.advanced-linear {
    /* Gradient with transparency */
    background: linear-gradient(135deg,
        rgba(59, 130, 246, 0.9) 0%,
        rgba(139, 92, 246, 0.7) 100%
    );

    /* Sharp color transitions */
    background: linear-gradient(90deg,
        #3b82f6 0% 50%,
        #ef4444 50% 100%
    );

    /* Complex multi-stop gradient */
    background: linear-gradient(45deg,
        #ff0000 0%,
        #ff8000 16.66%,
        #ffff00 33.33%,
        #80ff00 50%,
        #00ff80 66.66%,
        #0080ff 83.33%,
        #8000ff 100%
    );
}

/* Practical gradient examples */
.gradient-button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 12px 24px;
    border-radius: 8px;
    transition: all 0.3s ease;
}

.gradient-button:hover {
    background: linear-gradient(135deg, #5a67d8 0%, #6b46c1 100%);
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
}

.gradient-header {
    background: linear-gradient(135deg,
        #1e3a8a 0%,
        #3b82f6 50%,
        #06b6d4 100%
    );
    color: white;
    padding: 60px 0;
    text-align: center;
}

.gradient-overlay {
    background: linear-gradient(
        to bottom,
        transparent 0%,
        rgba(0, 0, 0, 0.7) 100%
    );
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
}
```

### **2. Radial Gradients**

```css
/* Basic radial gradients */
.radial-gradients {
    /* Simple radial gradient */
    background: radial-gradient(circle, #3b82f6, #1e40af);

    /* Elliptical gradient */
    background: radial-gradient(ellipse, #ff6b6b, #4ecdc4);

    /* Positioned radial gradient */
    background: radial-gradient(circle at top left, #667eea, #764ba2);

    /* Sized radial gradient */
    background: radial-gradient(circle 200px at center, #ff9a9e, #fecfef);
}

/* Advanced radial gradients */
.advanced-radial {
    /* Multiple color stops */
    background: radial-gradient(circle at center,
        #ffffff 0%,
        #f0f0f0 30%,
        #d0d0d0 60%,
        #b0b0b0 100%
    );

    /* Gradient with different spread */
    background: radial-gradient(ellipse 300px 100px at center,
        rgba(59, 130, 246, 0.8) 0%,
        transparent 70%
    );

    /* Spotlight effect */
    background: radial-gradient(circle 400px at 30% 20%,
        rgba(255, 255, 255, 0.1) 0%,
        transparent 50%
    );
}

/* Practical radial gradient examples */
.radial-button {
    background: radial-gradient(circle at center,
        #4ade80 0%,
        #22c55e 50%,
        #16a34a 100%
    );
    color: white;
    border: none;
    padding: 12px 24px;
    border-radius: 50px;
    position: relative;
    overflow: hidden;
}

.radial-button::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    width: 0;
    height: 0;
    background: radial-gradient(circle,
        rgba(255, 255, 255, 0.3) 0%,
        transparent 70%
    );
    border-radius: 50%;
    transform: translate(-50%, -50%);
    transition: all 0.3s ease;
}

.radial-button:hover::before {
    width: 300px;
    height: 300px;
}

.spotlight-section {
    background:
        radial-gradient(circle 600px at 80% 20%,
            rgba(59, 130, 246, 0.1) 0%,
            transparent 50%
        ),
        radial-gradient(circle 400px at 20% 80%,
            rgba(139, 92, 246, 0.1) 0%,
            transparent 50%
        ),
        #f8fafc;
}
```

### **3. Conic Gradients**

```css
/* Basic conic gradients */
.conic-gradients {
    /* Simple conic gradient */
    background: conic-gradient(from 0deg, #ff0000, #ff8000, #ffff00, #80ff00, #00ff00);

    /* Rainbow wheel */
    background: conic-gradient(from 0deg at center,
        #ff0000 0deg,
        #ff8000 60deg,
        #ffff00 120deg,
        #80ff00 180deg,
        #00ff80 240deg,
        #0080ff 300deg,
        #ff0000 360deg
    );

    /* Positioned conic gradient */
    background: conic-gradient(from 45deg at 30% 70%, #3b82f6, #8b5cf6, #ec4899);
}

/* Practical conic gradient examples */
.progress-circle {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background: conic-gradient(from 0deg,
        #3b82f6 0deg 120deg,        /* 33% progress */
        #e5e7eb 120deg 360deg
    );
    position: relative;
}

.progress-circle::after {
    content: '';
    position: absolute;
    top: 10px;
    left: 10px;
    right: 10px;
    bottom: 10px;
    background: white;
    border-radius: 50%;
}

.pie-chart {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    background: conic-gradient(
        #ff6b6b 0deg 90deg,         /* 25% - Red */
        #4ecdc4 90deg 180deg,       /* 25% - Teal */
        #45b7d1 180deg 270deg,      /* 25% - Blue */
        #f9ca24 270deg 360deg       /* 25% - Yellow */
    );
}

.loading-spinner {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: conic-gradient(from 0deg,
        transparent 0deg 270deg,
        #3b82f6 270deg 360deg
    );
    animation: spin 1s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}
```

---

## 🔗 **Background Attachment**

Background attachment controls how backgrounds behave during scrolling:

### **1. Background Attachment Options**

```css
/* Background attachment options */
.attachment-scroll {
    background-image: url('image.jpg');
    background-attachment: scroll;      /* Default - scrolls with content */
    background-size: cover;
    background-position: center;
}

.attachment-fixed {
    background-image: url('parallax-bg.jpg');
    background-attachment: fixed;       /* Fixed to viewport - parallax effect */
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

.attachment-local {
    background-image: url('pattern.png');
    background-attachment: local;       /* Scrolls with element's content */
    background-repeat: repeat;
    overflow-y: auto;
    height: 300px;
}
```

### **2. Parallax Effects**

```css
/* Simple parallax effect */
.parallax-section {
    height: 100vh;
    background-image: url('mountain-landscape.jpg');
    background-attachment: fixed;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    text-align: center;
}

.parallax-content {
    background: rgba(0, 0, 0, 0.6);
    padding: 40px;
    border-radius: 12px;
    backdrop-filter: blur(10px);
}

/* Multi-layer parallax */
.parallax-container {
    height: 100vh;
    overflow-x: hidden;
    overflow-y: auto;
    perspective: 1px;
}

.parallax-layer {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
}

.parallax-background {
    transform: translateZ(-1px) scale(2);
    background-image: url('far-mountains.jpg');
    background-size: cover;
    background-position: center;
}

.parallax-midground {
    transform: translateZ(-0.5px) scale(1.5);
    background-image: url('near-mountains.png');
    background-size: cover;
    background-position: bottom;
}

.parallax-foreground {
    transform: translateZ(0);
    background: linear-gradient(transparent 50%, rgba(0,0,0,0.8) 100%);
}
```

---

## 🎭 **Advanced Background Techniques**

### **1. Multiple Background Layers**

```css
/* Complex multi-layer backgrounds */
.multi-layer-background {
    background:
        /* Top layer: Overlay gradient */
        linear-gradient(135deg,
            rgba(59, 130, 246, 0.8) 0%,
            rgba(139, 92, 246, 0.6) 100%
        ),
        /* Middle layer: Pattern */
        url('data:image/svg+xml,<svg width="60" height="60" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="dots" x="0" y="0" width="20" height="20" patternUnits="userSpaceOnUse"><circle cx="10" cy="10" r="2" fill="rgba(255,255,255,0.1)"/></pattern></defs><rect width="100%" height="100%" fill="url(%23dots)"/></svg>'),
        /* Bottom layer: Main image */
        url('hero-background.jpg');

    background-size:
        cover,          /* Gradient covers all */
        60px 60px,      /* Pattern size */
        cover;          /* Image covers all */

    background-position:
        center,         /* Gradient position */
        0 0,           /* Pattern position */
        center;         /* Image position */

    background-repeat:
        no-repeat,      /* No gradient repeat */
        repeat,         /* Pattern repeats */
        no-repeat;      /* No image repeat */
}

/* Texture overlay system */
.textured-background {
    background:
        /* Texture overlay */
        url('paper-texture.png'),
        /* Color base */
        linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);

    background-size:
        300px 300px,    /* Texture size */
        cover;          /* Gradient size */

    background-repeat:
        repeat,         /* Repeat texture */
        no-repeat;      /* No gradient repeat */

    background-blend-mode: multiply; /* Blend texture with gradient */
}

/* Dynamic background system */
.dynamic-background {
    background:
        var(--overlay-gradient, linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3))),
        var(--background-image, url('default-bg.jpg'));

    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    transition: all 0.5s ease;
}

/* Different states */
.dynamic-background.state-primary {
    --overlay-gradient: linear-gradient(
        rgba(59, 130, 246, 0.7),
        rgba(59, 130, 246, 0.5)
    );
    --background-image: url('primary-bg.jpg');
}

.dynamic-background.state-success {
    --overlay-gradient: linear-gradient(
        rgba(16, 185, 129, 0.7),
        rgba(16, 185, 129, 0.5)
    );
    --background-image: url('success-bg.jpg');
}
```

### **2. Background Blend Modes**

```css
/* Background blend modes */
.blend-modes {
    background:
        linear-gradient(45deg, #ff6b6b, #4ecdc4),
        url('texture.jpg');
    background-size: cover;
    background-position: center;

    /* Blend mode options */
    background-blend-mode: multiply;    /* Darken effect */
    background-blend-mode: screen;      /* Lighten effect */
    background-blend-mode: overlay;     /* Contrast effect */
    background-blend-mode: soft-light;  /* Subtle effect */
    background-blend-mode: hard-light;  /* Strong effect */
    background-blend-mode: color-dodge; /* Bright effect */
    background-blend-mode: color-burn;  /* Dark effect */
    background-blend-mode: difference;  /* Invert effect */
    background-blend-mode: exclusion;   /* Subtle invert */
    background-blend-mode: hue;         /* Hue only */
    background-blend-mode: saturation;  /* Saturation only */
    background-blend-mode: color;       /* Color only */
    background-blend-mode: luminosity;  /* Brightness only */
}

/* Practical blend mode examples */
.photo-filter {
    background:
        linear-gradient(45deg, #ff9a56, #ffad56),
        url('photo.jpg');
    background-size: cover;
    background-position: center;
    background-blend-mode: multiply;
    transition: background-blend-mode 0.3s ease;
}

.photo-filter:hover {
    background-blend-mode: normal;
}

.duotone-effect {
    background:
        linear-gradient(45deg, #3b82f6, #8b5cf6),
        url('portrait.jpg');
    background-size: cover;
    background-position: center;
    background-blend-mode: multiply;
}

.vintage-effect {
    background:
        radial-gradient(circle at center,
            rgba(255, 223, 186, 0.8) 0%,
            rgba(139, 69, 19, 0.6) 100%
        ),
        url('old-photo.jpg');
    background-size: cover;
    background-position: center;
    background-blend-mode: overlay;
}
```

### **3. Responsive Background Strategies**

```css
/* Mobile-first responsive backgrounds */
.responsive-hero {
    /* Mobile base */
    background:
        linear-gradient(135deg,
            rgba(59, 130, 246, 0.8),
            rgba(139, 92, 246, 0.8)
        ),
        url('hero-mobile.jpg');
    background-size: cover;
    background-position: center;
    min-height: 50vh;
}

/* Tablet */
@media (min-width: 768px) {
    .responsive-hero {
        background-image:
            linear-gradient(135deg,
                rgba(59, 130, 246, 0.7),
                rgba(139, 92, 246, 0.7)
            ),
            url('hero-tablet.jpg');
        min-height: 60vh;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .responsive-hero {
        background-image:
            linear-gradient(135deg,
                rgba(59, 130, 246, 0.6),
                rgba(139, 92, 246, 0.6)
            ),
            url('hero-desktop.jpg');
        min-height: 80vh;
    }
}

/* High-resolution displays */
@media (min-resolution: 2dppx) {
    .responsive-hero {
        background-image:
            linear-gradient(135deg,
                rgba(59, 130, 246, 0.6),
                rgba(139, 92, 246, 0.6)
            ),
            url('hero-desktop@2x.jpg');
    }
}

/* Responsive background sizing */
.adaptive-background {
    background-image: url('pattern.svg');
    background-size: 100px 100px;      /* Small pattern for mobile */
    background-repeat: repeat;
}

@media (min-width: 768px) {
    .adaptive-background {
        background-size: 150px 150px;  /* Medium pattern for tablet */
    }
}

@media (min-width: 1024px) {
    .adaptive-background {
        background-size: 200px 200px;  /* Large pattern for desktop */
    }
}

/* Performance-conscious loading */
.progressive-background {
    /* Low-quality placeholder */
    background: linear-gradient(135deg, #e5e7eb, #f3f4f6);
    background-size: cover;
    background-position: center;
}

.progressive-background.loaded {
    /* High-quality image loads progressively */
    background-image: url('high-quality-image.jpg');
    transition: opacity 0.5s ease;
}
```

---

## 🎯 **Practical Examples**

### **Example 1: Hero Section with Advanced Background**

```html
<section class="hero-section">
    <div class="hero-content">
        <h1 class="hero-title">Welcome to Our Platform</h1>
        <p class="hero-subtitle">Discover amazing features and beautiful design</p>
        <div class="hero-actions">
            <button class="btn-primary">Get Started</button>
            <button class="btn-secondary">Learn More</button>
        </div>
    </div>
    <div class="hero-decoration"></div>
</section>
```

```css
/* Advanced hero section */
.hero-section {
    position: relative;
    height: 100vh;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;

    /* Multi-layer background */
    background:
        /* Animated overlay */
        linear-gradient(135deg,
            rgba(59, 130, 246, 0.8) 0%,
            rgba(139, 92, 246, 0.6) 50%,
            rgba(236, 72, 153, 0.8) 100%
        ),
        /* Subtle pattern */
        url('data:image/svg+xml,<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="grid" width="50" height="50" patternUnits="userSpaceOnUse"><path d="M 50 0 L 0 0 0 50" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="1"/></pattern></defs><rect width="100%" height="100%" fill="url(%23grid)"/></svg>'),
        /* Main background image */
        url('hero-background.jpg');

    background-size:
        cover,          /* Gradient covers all */
        100px 100px,    /* Pattern size */
        cover;          /* Image covers all */

    background-position:
        center,         /* Gradient position */
        0 0,           /* Pattern position */
        center;         /* Image position */

    background-attachment:
        scroll,         /* Gradient scrolls normally */
        scroll,         /* Pattern scrolls normally */
        fixed;          /* Image creates parallax effect */

    background-repeat:
        no-repeat,      /* No gradient repeat */
        repeat,         /* Pattern repeats */
        no-repeat;      /* No image repeat */
}

/* Animated gradient overlay */
.hero-section::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(45deg,
        rgba(59, 130, 246, 0.3),
        rgba(139, 92, 246, 0.2),
        rgba(236, 72, 153, 0.3),
        rgba(59, 130, 246, 0.3)
    );
    background-size: 400% 400%;
    animation: gradientShift 8s ease infinite;
    opacity: 0.7;
}

@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* Hero content */
.hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    color: white;
    max-width: 800px;
    padding: 0 20px;
}

.hero-title {
    font-size: 3.5rem;
    font-weight: 700;
    margin: 0 0 20px 0;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
    animation: fadeInUp 1s ease 0.2s both;
}

.hero-subtitle {
    font-size: 1.5rem;
    margin: 0 0 40px 0;
    opacity: 0.9;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
    animation: fadeInUp 1s ease 0.4s both;
}

.hero-actions {
    display: flex;
    gap: 20px;
    justify-content: center;
    animation: fadeInUp 1s ease 0.6s both;
}

/* Hero buttons */
.btn-primary {
    background: linear-gradient(135deg, #3b82f6, #1d4ed8);
    color: white;
    border: none;
    padding: 15px 30px;
    border-radius: 50px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(59, 130, 246, 0.3);
}

.btn-primary:hover {
    background: linear-gradient(135deg, #2563eb, #1e40af);
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(59, 130, 246, 0.4);
}

.btn-secondary {
    background: rgba(255, 255, 255, 0.1);
    color: white;
    border: 2px solid rgba(255, 255, 255, 0.3);
    padding: 13px 28px;
    border-radius: 50px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
}

.btn-secondary:hover {
    background: rgba(255, 255, 255, 0.2);
    border-color: rgba(255, 255, 255, 0.5);
    transform: translateY(-2px);
}

/* Decorative elements */
.hero-decoration {
    position: absolute;
    top: 20%;
    right: 10%;
    width: 200px;
    height: 200px;
    background: radial-gradient(circle,
        rgba(255, 255, 255, 0.1) 0%,
        transparent 70%
    );
    border-radius: 50%;
    animation: float 6s ease-in-out infinite;
}

.hero-decoration::before {
    content: '';
    position: absolute;
    top: 60%;
    left: -30%;
    width: 100px;
    height: 100px;
    background: radial-gradient(circle,
        rgba(236, 72, 153, 0.2) 0%,
        transparent 70%
    );
    border-radius: 50%;
    animation: float 4s ease-in-out infinite reverse;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes float {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-20px) rotate(180deg); }
}

/* Responsive hero */
@media (max-width: 768px) {
    .hero-section {
        height: 100vh;
        background-attachment: scroll; /* Disable parallax on mobile */
    }

    .hero-title {
        font-size: 2.5rem;
    }

    .hero-subtitle {
        font-size: 1.2rem;
    }

    .hero-actions {
        flex-direction: column;
        align-items: center;
    }

    .btn-primary,
    .btn-secondary {
        width: 200px;
    }
}
```

### **Example 2: Card Grid with Unique Backgrounds**

```html
<div class="card-grid">
    <div class="card card-gradient">
        <div class="card-content">
            <h3>Gradient Card</h3>
            <p>Beautiful gradient background with smooth transitions.</p>
            <button class="card-button">Explore</button>
        </div>
    </div>

    <div class="card card-pattern">
        <div class="card-content">
            <h3>Pattern Card</h3>
            <p>Geometric patterns create visual interest and depth.</p>
            <button class="card-button">Discover</button>
        </div>
    </div>

    <div class="card card-image">
        <div class="card-content">
            <h3>Image Card</h3>
            <p>High-quality images with overlay effects.</p>
            <button class="card-button">View</button>
        </div>
    </div>

    <div class="card card-blend">
        <div class="card-content">
            <h3>Blend Mode Card</h3>
            <p>Creative blend modes for unique visual effects.</p>
            <button class="card-button">Learn</button>
        </div>
    </div>

    <div class="card card-animated">
        <div class="card-content">
            <h3>Animated Card</h3>
            <p>Dynamic backgrounds that respond to interaction.</p>
            <button class="card-button">Interact</button>
        </div>
    </div>

    <div class="card card-texture">
        <div class="card-content">
            <h3>Texture Card</h3>
            <p>Rich textures add tactile visual appeal.</p>
            <button class="card-button">Feel</button>
        </div>
    </div>
</div>
```

```css
/* Card grid system */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
    padding: 40px 20px;
    max-width: 1200px;
    margin: 0 auto;
}

/* Base card styles */
.card {
    position: relative;
    height: 300px;
    border-radius: 16px;
    overflow: hidden;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
}

.card-content {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 30px;
    background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
    color: white;
    transform: translateY(50%);
    transition: transform 0.3s ease;
}

.card:hover .card-content {
    transform: translateY(0);
}

.card-content h3 {
    margin: 0 0 10px 0;
    font-size: 1.5rem;
    font-weight: 600;
}

.card-content p {
    margin: 0 0 20px 0;
    opacity: 0.9;
    line-height: 1.5;
}

.card-button {
    background: rgba(255, 255, 255, 0.2);
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.3);
    padding: 8px 20px;
    border-radius: 25px;
    font-size: 0.9rem;
    cursor: pointer;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
}

.card-button:hover {
    background: rgba(255, 255, 255, 0.3);
    border-color: rgba(255, 255, 255, 0.5);
}

/* Gradient card */
.card-gradient {
    background: linear-gradient(135deg,
        #667eea 0%,
        #764ba2 50%,
        #f093fb 100%
    );
    background-size: 200% 200%;
    animation: gradientFlow 4s ease infinite;
}

@keyframes gradientFlow {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* Pattern card */
.card-pattern {
    background:
        linear-gradient(135deg, rgba(52, 152, 219, 0.8), rgba(155, 89, 182, 0.8)),
        url('data:image/svg+xml,<svg width="80" height="80" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="hexagon" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse"><polygon points="20,5 35,15 35,25 20,35 5,25 5,15" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="1"/></pattern></defs><rect width="100%" height="100%" fill="url(%23hexagon)"/></svg>');
    background-size:
        cover,
        80px 80px;
}

/* Image card */
.card-image {
    background:
        linear-gradient(135deg,
            rgba(0, 0, 0, 0.4),
            rgba(0, 0, 0, 0.6)
        ),
        url('nature-landscape.jpg');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

.card-image:hover {
    background-size: 110%, cover;
}

/* Blend mode card */
.card-blend {
    background:
        linear-gradient(45deg, #ff6b6b, #4ecdc4),
        url('abstract-texture.jpg');
    background-size: cover;
    background-position: center;
    background-blend-mode: multiply;
    transition: background-blend-mode 0.3s ease;
}

.card-blend:hover {
    background-blend-mode: overlay;
}

/* Animated card */
.card-animated {
    background: radial-gradient(circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(59, 130, 246, 0.8) 0%,
        rgba(139, 92, 246, 0.6) 50%,
        rgba(236, 72, 153, 0.8) 100%
    );
    background-size: 300% 300%;
    transition: background-position 0.3s ease;
}

/* Texture card */
.card-texture {
    background:
        linear-gradient(135deg,
            rgba(139, 69, 19, 0.8),
            rgba(160, 82, 45, 0.8)
        ),
        url('wood-texture.jpg');
    background-size: cover;
    background-position: center;
    background-blend-mode: multiply;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .card-grid {
        grid-template-columns: 1fr;
        gap: 20px;
        padding: 20px 15px;
    }

    .card {
        height: 250px;
    }

    .card-content {
        padding: 20px;
    }

    .card-content h3 {
        font-size: 1.3rem;
    }
}
```

---

## 🏁 **Summary**

CSS Background properties provide powerful tools for creating visually stunning and professional web designs. Key takeaways:

### **Background Properties**
- **background-color** - Solid colors with transparency support
- **background-image** - Images, patterns, and multiple layers
- **background-size** - Control image sizing (cover, contain, specific dimensions)
- **background-position** - Precise image positioning and focal points
- **background-repeat** - Control image repetition patterns
- **background-attachment** - Scroll behavior and parallax effects

### **Gradient Types**
- **Linear Gradients** - Directional color transitions with multiple stops
- **Radial Gradients** - Circular/elliptical color transitions from center points
- **Conic Gradients** - Angular color transitions for progress indicators and pie charts

### **Advanced Techniques**
- **Multiple Backgrounds** - Layer images, gradients, and patterns
- **Blend Modes** - Creative color mixing and visual effects
- **CSS Custom Properties** - Dynamic and themeable background systems
- **Performance Optimization** - Efficient loading and responsive techniques

### **Best Practices**
- Use **semantic background colors** for status indicators and UI states
- Implement **responsive background strategies** for different screen sizes
- Apply **performance-conscious techniques** for fast loading
- Create **accessible designs** with sufficient contrast ratios
- Use **CSS custom properties** for maintainable theming systems
- Optimize **background images** for web delivery (WebP, proper sizing)

### **Modern Features**
- **backdrop-filter** for advanced blur and filter effects
- **background-blend-mode** for creative visual mixing
- **conic-gradient** for progress indicators and data visualization
- **CSS custom properties** for dynamic theming
- **High-DPI support** for sharp images on retina displays

### **Next Steps**
- Practice creating complex multi-layer background effects
- Learn advanced gradient techniques and animations
- Master background performance optimization
- Explore CSS blend modes and filter effects
- Study modern background features and browser support
- Develop comprehensive background design systems

---

**[← Previous: Position Property](../06-Position-Property/README.md)** | **[Next: Fonts →](../08-Fonts/README.md)**

---

*Master backgrounds, master visual impact! 🖼️*