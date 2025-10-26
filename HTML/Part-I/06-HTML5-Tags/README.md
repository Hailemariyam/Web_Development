# 🏷️ HTML5 Tags - Modern Web Structure & Semantics

## 📋 **Overview**
HTML5 introduced a revolutionary set of semantic tags that fundamentally changed how we structure web content. These modern tags go beyond the generic `<div>` and `<span>` elements, providing meaningful structure that both browsers and assistive technologies can understand. HTML5 semantic tags make web content more accessible, improve SEO, and create cleaner, more maintainable code that clearly communicates the purpose and meaning of different content sections.

### **Why HTML5 Tags Matter**
- **Semantic Meaning** - Tags convey the purpose and importance of content
- **Accessibility** - Screen readers and assistive technologies understand content structure
- **SEO Benefits** - Search engines better understand and index your content
- **Code Clarity** - Self-documenting code that's easier to read and maintain
- **Browser Support** - Modern browsers provide enhanced functionality for semantic elements
- **Future-Proof** - Standards-compliant structure that evolves with the web

---

## 🎯 **Learning Objectives**

By the end of this section, you will:
- **Master Semantic Structure** - Understand and implement proper HTML5 document structure
- **Use Layout Elements** - Apply `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`
- **Implement Content Tags** - Utilize `<aside>`, `<figure>`, `<figcaption>`, and content grouping elements
- **Apply Interactive Elements** - Use `<details>`, `<summary>`, and modern form elements
- **Understand Accessibility** - Create inclusive content with proper semantic markup
- **Optimize for SEO** - Structure content for better search engine understanding
- **Build Modern Layouts** - Create responsive, semantic page structures
- **Debug Semantic Issues** - Validate and troubleshoot HTML5 semantic markup

---

## 🏗️ **Document Structure Elements**

### **1. Main Layout Container**

```html
<!-- Complete HTML5 Document Structure -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern HTML5 Structure</title>
</head>
<body>
    <!-- Page Header -->
    <header>
        <h1>Website Title</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Content Area -->
    <main>
        <section id="hero">
            <h2>Welcome to Our Website</h2>
            <p>Discover amazing content and services.</p>
        </section>

        <section id="content">
            <article>
                <h3>Article Title</h3>
                <p>Article content goes here...</p>
            </article>
        </section>
    </main>

    <!-- Sidebar Content -->
    <aside>
        <h3>Related Links</h3>
        <ul>
            <li><a href="#link1">Related Link 1</a></li>
            <li><a href="#link2">Related Link 2</a></li>
        </ul>
    </aside>

    <!-- Page Footer -->
    <footer>
        <p>&copy; 2023 Your Website. All rights reserved.</p>
    </footer>
</body>
</html>
```

### **2. Header Element**

```html
<!-- Site Header with Navigation -->
<header role="banner">
    <!-- Logo and Site Title -->
    <div class="site-branding">
        <img src="logo.png" alt="Company Logo">
        <h1>Company Name</h1>
        <p class="tagline">Your trusted partner in success</p>
    </div>

    <!-- Primary Navigation -->
    <nav role="navigation" aria-label="Main navigation">
        <ul>
            <li><a href="/" aria-current="page">Home</a></li>
            <li><a href="/about">About Us</a></li>
            <li><a href="/services">Services</a></li>
            <li><a href="/portfolio">Portfolio</a></li>
            <li><a href="/contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Search and User Actions -->
    <div class="header-actions">
        <form role="search">
            <label for="search">Search:</label>
            <input type="search" id="search" name="search" placeholder="Search our site...">
            <button type="submit">Search</button>
        </form>

        <div class="user-menu">
            <a href="/login">Login</a>
            <a href="/register">Sign Up</a>
        </div>
    </div>
</header>

<!-- Article Header -->
<article>
    <header>
        <h2>Article Title: The Future of Web Development</h2>
        <p class="meta">
            Published on <time datetime="2023-10-15">October 15, 2023</time>
            by <a href="/author/jane-doe">Jane Doe</a>
        </p>
        <p class="summary">
            Exploring the latest trends and technologies shaping modern web development.
        </p>
    </header>

    <div class="article-content">
        <!-- Article content here -->
    </div>
</article>

<!-- Section Header -->
<section>
    <header>
        <h2>Our Services</h2>
        <p class="section-intro">
            We offer comprehensive solutions for your business needs.
        </p>
    </header>

    <div class="service-list">
        <!-- Services content here -->
    </div>
</section>
```

### **3. Navigation Element**

```html
<!-- Primary Site Navigation -->
<nav aria-label="Primary Navigation">
    <ul>
        <li><a href="/" aria-current="page">Home</a></li>
        <li><a href="/about">About</a></li>
        <li>
            <a href="/services" aria-expanded="false">Services</a>
            <!-- Dropdown submenu -->
            <ul>
                <li><a href="/services/web-design">Web Design</a></li>
                <li><a href="/services/development">Development</a></li>
                <li><a href="/services/consulting">Consulting</a></li>
            </ul>
        </li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>

<!-- Breadcrumb Navigation -->
<nav aria-label="Breadcrumb">
    <ol>
        <li><a href="/">Home</a></li>
        <li><a href="/products">Products</a></li>
        <li><a href="/products/laptops">Laptops</a></li>
        <li aria-current="page">Gaming Laptops</li>
    </ol>
</nav>

<!-- Pagination Navigation -->
<nav aria-label="Pagination">
    <ul>
        <li><a href="/page/1" aria-label="Go to previous page">Previous</a></li>
        <li><a href="/page/1">1</a></li>
        <li><a href="/page/2" aria-current="page">2</a></li>
        <li><a href="/page/3">3</a></li>
        <li><a href="/page/3" aria-label="Go to next page">Next</a></li>
    </ul>
</nav>

<!-- Table of Contents Navigation -->
<nav aria-label="Table of Contents">
    <h3>Contents</h3>
    <ol>
        <li><a href="#introduction">Introduction</a></li>
        <li><a href="#getting-started">Getting Started</a></li>
        <li>
            <a href="#advanced-topics">Advanced Topics</a>
            <ol>
                <li><a href="#performance">Performance</a></li>
                <li><a href="#security">Security</a></li>
            </ol>
        </li>
        <li><a href="#conclusion">Conclusion</a></li>
    </ol>
</nav>

<!-- Social Media Navigation -->
<nav aria-label="Social Media Links">
    <ul>
        <li><a href="https://facebook.com/company" target="_blank" rel="noopener">Facebook</a></li>
        <li><a href="https://twitter.com/company" target="_blank" rel="noopener">Twitter</a></li>
        <li><a href="https://linkedin.com/company" target="_blank" rel="noopener">LinkedIn</a></li>
    </ul>
</nav>
```

---

## 📄 **Content Organization Elements**

### **1. Main Content Container**

```html
<!-- Primary Content Area -->
<main role="main">
    <h1>Page Title: Complete Guide to HTML5</h1>

    <!-- Hero Section -->
    <section class="hero">
        <h2>Master Modern HTML5 Development</h2>
        <p>Learn the latest HTML5 features and best practices for building modern, accessible websites.</p>
        <a href="#get-started" class="cta-button">Get Started</a>
    </section>

    <!-- Main Content Sections -->
    <section id="introduction">
        <h2>Introduction to HTML5</h2>
        <p>HTML5 represents a major evolution in web standards...</p>
    </section>

    <section id="features">
        <h2>Key HTML5 Features</h2>
        <article>
            <h3>Semantic Elements</h3>
            <p>Meaningful markup that describes content structure...</p>
        </article>

        <article>
            <h3>Form Enhancements</h3>
            <p>New input types and validation features...</p>
        </article>
    </section>
</main>

<!-- Skip to Main Content Link (Accessibility) -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<main id="main-content">
    <!-- Main page content -->
</main>

<!-- Multiple Main Elements (Single Page Apps) -->
<!-- Note: Only one main element should be visible at a time -->
<main class="page home-page">
    <h1>Welcome to Our Homepage</h1>
    <!-- Home page content -->
</main>

<main class="page about-page" hidden>
    <h1>About Our Company</h1>
    <!-- About page content -->
</main>
```

### **2. Section Element**

```html
<!-- Thematic Content Sections -->
<main>
    <!-- Introduction Section -->
    <section id="introduction">
        <h2>Getting Started with Web Development</h2>
        <p>Web development is an exciting field that combines creativity with technical skills...</p>

        <article>
            <h3>What is Web Development?</h3>
            <p>Web development involves creating and maintaining websites and web applications...</p>
        </article>

        <article>
            <h3>Types of Web Development</h3>
            <ul>
                <li>Frontend Development</li>
                <li>Backend Development</li>
                <li>Full-Stack Development</li>
            </ul>
        </article>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2>Essential Skills</h2>
        <p>To become a successful web developer, you'll need to master several key technologies:</p>

        <div class="skill-categories">
            <article>
                <h3>Frontend Skills</h3>
                <ul>
                    <li>HTML5 & Semantic Markup</li>
                    <li>CSS3 & Responsive Design</li>
                    <li>JavaScript & Modern Frameworks</li>
                </ul>
            </article>

            <article>
                <h3>Backend Skills</h3>
                <ul>
                    <li>Server-Side Programming</li>
                    <li>Database Management</li>
                    <li>API Development</li>
                </ul>
            </article>
        </div>
    </section>

    <!-- Resources Section -->
    <section id="resources">
        <h2>Learning Resources</h2>
        <p>Here are some excellent resources to help you on your learning journey:</p>

        <section class="resource-category">
            <h3>Online Courses</h3>
            <ul>
                <li><a href="#course1">Complete Web Development Bootcamp</a></li>
                <li><a href="#course2">Advanced JavaScript Concepts</a></li>
            </ul>
        </section>

        <section class="resource-category">
            <h3>Documentation</h3>
            <ul>
                <li><a href="https://developer.mozilla.org">MDN Web Docs</a></li>
                <li><a href="https://www.w3.org">W3C Standards</a></li>
            </ul>
        </section>
    </section>
</main>

<!-- Sectioning with Articles -->
<section class="blog-posts">
    <h2>Latest Blog Posts</h2>

    <article>
        <header>
            <h3>Building Responsive Layouts</h3>
            <time datetime="2023-10-15">October 15, 2023</time>
        </header>
        <p>Learn how to create layouts that work on any device...</p>
        <footer>
            <a href="/blog/responsive-layouts">Read more</a>
        </footer>
    </article>

    <article>
        <header>
            <h3>JavaScript ES6 Features</h3>
            <time datetime="2023-10-12">October 12, 2023</time>
        </header>
        <p>Discover the powerful features introduced in ES6...</p>
        <footer>
            <a href="/blog/es6-features">Read more</a>
        </footer>
    </article>
</section>
```

### **3. Article Element**

```html
<!-- Standalone Content Articles -->
<article class="blog-post">
    <header>
        <h1>The Future of Web Development: Trends to Watch</h1>
        <div class="article-meta">
            <address class="author">
                By <a rel="author" href="/authors/jane-smith">Jane Smith</a>
            </address>
            <time datetime="2023-10-15T10:30:00Z" pubdate>
                Published on October 15, 2023
            </time>
            <div class="reading-time">
                <span>5 min read</span>
            </div>
        </div>
        <p class="article-summary">
            Exploring the emerging technologies and methodologies that will shape web development in the coming years.
        </p>
    </header>

    <div class="article-content">
        <section>
            <h2>Introduction</h2>
            <p>The web development landscape is constantly evolving, with new technologies and approaches emerging regularly...</p>
        </section>

        <section>
            <h2>Emerging Technologies</h2>

            <section>
                <h3>WebAssembly</h3>
                <p>WebAssembly (WASM) is revolutionizing web performance by allowing near-native execution speeds...</p>

                <figure>
                    <img src="webassembly-performance.png" alt="WebAssembly performance comparison chart">
                    <figcaption>Performance comparison between JavaScript and WebAssembly</figcaption>
                </figure>
            </section>

            <section>
                <h3>Progressive Web Apps</h3>
                <p>PWAs bridge the gap between web and native applications...</p>
            </section>
        </section>

        <section>
            <h2>Best Practices</h2>
            <ul>
                <li>Prioritize performance and accessibility</li>
                <li>Embrace modern CSS features</li>
                <li>Use semantic HTML5 elements</li>
                <li>Implement proper error handling</li>
            </ul>
        </section>
    </div>

    <footer>
        <div class="article-tags">
            <h3>Tags:</h3>
            <ul>
                <li><a href="/tags/web-development">#WebDevelopment</a></li>
                <li><a href="/tags/technology">#Technology</a></li>
                <li><a href="/tags/trends">#Trends</a></li>
            </ul>
        </div>

        <div class="share-buttons">
            <h3>Share this article:</h3>
            <a href="#" class="share-twitter">Twitter</a>
            <a href="#" class="share-facebook">Facebook</a>
            <a href="#" class="share-linkedin">LinkedIn</a>
        </div>

        <div class="related-articles">
            <h3>Related Articles:</h3>
            <ul>
                <li><a href="/articles/responsive-design">Mastering Responsive Design</a></li>
                <li><a href="/articles/javascript-frameworks">Choosing the Right JavaScript Framework</a></li>
            </ul>
        </div>
    </footer>
</article>

<!-- News Article -->
<article class="news-item">
    <header>
        <h2>Tech Company Announces New Web Standards Initiative</h2>
        <time datetime="2023-10-15T14:30:00Z">
            October 15, 2023, 2:30 PM
        </time>
        <address>
            By <a href="/reporters/john-doe">John Doe</a>, Technology Reporter
        </address>
    </header>

    <p class="lead">
        A major technology company has announced a new initiative to advance web standards and improve cross-browser compatibility.
    </p>

    <p>The initiative, launched today, aims to address common development challenges and promote better web experiences for users worldwide...</p>

    <footer>
        <p class="correction">
            <strong>Correction:</strong> An earlier version of this article incorrectly stated the launch date. This has been corrected.
        </p>
    </footer>
</article>

<!-- Product Review Article -->
<article class="product-review">
    <header>
        <h2>Review: Latest Web Development Tool</h2>
        <div class="rating" aria-label="4 out of 5 stars">
            <span class="stars">★★★★☆</span>
            <span class="rating-text">4/5 stars</span>
        </div>
    </header>

    <section class="pros-cons">
        <div class="pros">
            <h3>Pros</h3>
            <ul>
                <li>Intuitive user interface</li>
                <li>Excellent performance</li>
                <li>Strong community support</li>
            </ul>
        </div>

        <div class="cons">
            <h3>Cons</h3>
            <ul>
                <li>Steep learning curve</li>
                <li>Limited free tier</li>
            </ul>
        </div>
    </section>

    <footer>
        <p><strong>Bottom Line:</strong> A solid choice for experienced developers looking for advanced features.</p>
    </footer>
</article>
```

---

## 🔍 **Content Enhancement Elements**

### **1. Aside Element**

```html
<!-- Page Sidebar -->
<aside class="sidebar" role="complementary">
    <section class="widget">
        <h3>About the Author</h3>
        <div class="author-bio">
            <img src="author-photo.jpg" alt="Jane Smith" class="author-photo">
            <p>Jane Smith is a senior web developer with over 10 years of experience in creating modern, accessible websites.</p>
            <a href="/author/jane-smith">View all articles by Jane</a>
        </div>
    </section>

    <section class="widget">
        <h3>Related Articles</h3>
        <ul>
            <li><a href="/articles/html5-best-practices">HTML5 Best Practices</a></li>
            <li><a href="/articles/accessibility-guide">Web Accessibility Guide</a></li>
            <li><a href="/articles/semantic-markup">Semantic Markup Principles</a></li>
        </ul>
    </section>

    <section class="widget">
        <h3>Quick Tips</h3>
        <div class="tip">
            <h4>💡 Pro Tip</h4>
            <p>Always use semantic HTML5 elements to improve accessibility and SEO.</p>
        </div>
    </section>

    <section class="widget">
        <h3>Subscribe to Newsletter</h3>
        <form>
            <label for="email">Email address:</label>
            <input type="email" id="email" name="email" required>
            <button type="submit">Subscribe</button>
        </form>
    </section>
</aside>

<!-- Article Aside -->
<article>
    <h1>Understanding CSS Grid Layout</h1>
    <p>CSS Grid is a powerful layout system that allows developers to create complex, responsive layouts with ease...</p>

    <aside class="callout">
        <h3>💡 Did You Know?</h3>
        <p>CSS Grid was first proposed in 2011 but didn't gain widespread browser support until 2017.</p>
    </aside>

    <p>The main advantage of CSS Grid over other layout methods is its two-dimensional nature...</p>

    <aside class="warning">
        <h3>⚠️ Browser Support Note</h3>
        <p>While CSS Grid has excellent modern browser support, always check compatibility for your target audience.</p>
    </aside>
</article>

<!-- Navigation Aside -->
<main>
    <article>
        <h1>Complete Web Development Guide</h1>

        <aside class="table-of-contents">
            <h2>Table of Contents</h2>
            <nav>
                <ol>
                    <li><a href="#introduction">Introduction</a></li>
                    <li><a href="#html-basics">HTML Basics</a></li>
                    <li><a href="#css-fundamentals">CSS Fundamentals</a></li>
                    <li><a href="#javascript-essentials">JavaScript Essentials</a></li>
                    <li><a href="#advanced-topics">Advanced Topics</a></li>
                </ol>
            </nav>
        </aside>

        <!-- Article content -->
    </article>
</main>

<!-- Advertisement Aside -->
<aside class="advertisement" aria-label="Advertisement">
    <h3>Sponsored Content</h3>
    <div class="ad-content">
        <img src="course-ad.jpg" alt="Web Development Course">
        <h4>Master Web Development</h4>
        <p>Join our comprehensive course and become a full-stack developer in 6 months.</p>
        <a href="/course" class="ad-link">Learn More</a>
    </div>
</aside>
```

### **2. Figure and Figcaption**

```html
<!-- Basic Figure with Caption -->
<figure>
    <img src="html5-structure.png" alt="HTML5 document structure diagram">
    <figcaption>
        Figure 1: Basic HTML5 document structure showing semantic elements and their relationships
    </figcaption>
</figure>

<!-- Code Example Figure -->
<figure class="code-example">
    <pre><code>
&lt;header&gt;
    &lt;h1&gt;Page Title&lt;/h1&gt;
    &lt;nav&gt;
        &lt;ul&gt;
            &lt;li&gt;&lt;a href="/"&gt;Home&lt;/a&gt;&lt;/li&gt;
            &lt;li&gt;&lt;a href="/about"&gt;About&lt;/a&gt;&lt;/li&gt;
        &lt;/ul&gt;
    &lt;/nav&gt;
&lt;/header&gt;
    </code></pre>
    <figcaption>
        <strong>Code Example 1:</strong> Basic HTML5 header structure with navigation
    </figcaption>
</figure>

<!-- Chart/Graph Figure -->
<figure class="chart">
    <div class="chart-container">
        <!-- Chart content (could be SVG, canvas, or image) -->
        <svg width="400" height="300">
            <!-- Chart SVG content -->
        </svg>
    </div>
    <figcaption>
        <strong>Chart 1:</strong> Browser support for HTML5 semantic elements over time (2010-2023)
        <details>
            <summary>View data source</summary>
            <p>Data compiled from <a href="https://caniuse.com">Can I Use</a> and browser usage statistics.</p>
        </details>
    </figcaption>
</figure>

<!-- Video Figure -->
<figure class="video-figure">
    <video controls width="600" height="400">
        <source src="html5-tutorial.mp4" type="video/mp4">
        <source src="html5-tutorial.webm" type="video/webm">
        <track kind="captions" src="captions.vtt" srclang="en" label="English captions">
        Your browser does not support the video element.
    </video>
    <figcaption>
        <strong>Video Tutorial:</strong> Introduction to HTML5 Semantic Elements
        <br>
        <small>Duration: 15 minutes | <a href="transcript.html">View transcript</a></small>
    </figcaption>
</figure>

<!-- Quote Figure -->
<figure class="quote-figure">
    <blockquote>
        <p>"The semantic web is not a separate web but an extension of the current one, in which information is given well-defined meaning, better enabling computers and people to work in cooperation."</p>
    </blockquote>
    <figcaption>
        — <cite>Tim Berners-Lee</cite>, Creator of the World Wide Web
    </figcaption>
</figure>

<!-- Multiple Images Figure -->
<figure class="image-gallery">
    <div class="gallery-grid">
        <img src="desktop-layout.png" alt="Desktop layout example">
        <img src="tablet-layout.png" alt="Tablet layout example">
        <img src="mobile-layout.png" alt="Mobile layout example">
    </div>
    <figcaption>
        <strong>Figure 2:</strong> Responsive design examples showing how the same content adapts to different screen sizes
    </figcaption>
</figure>

<!-- Complex Figure with Multiple Elements -->
<figure class="complex-example">
    <div class="example-content">
        <div class="html-preview">
            <iframe src="example.html" title="HTML example preview"></iframe>
        </div>
        <div class="code-source">
            <pre><code class="language-html">
&lt;section id="services"&gt;
    &lt;h2&gt;Our Services&lt;/h2&gt;
    &lt;article class="service"&gt;
        &lt;h3&gt;Web Design&lt;/h3&gt;
        &lt;p&gt;Beautiful, functional designs...&lt;/p&gt;
    &lt;/article&gt;
&lt;/section&gt;
            </code></pre>
        </div>
    </div>
    <figcaption>
        <strong>Interactive Example:</strong> HTML5 semantic structure with live preview and source code
        <br>
        <small><a href="example.html" target="_blank">Open in new window</a></small>
    </figcaption>
</figure>
```

---

## 🔚 **Footer Elements**

```html
<!-- Site Footer -->
<footer class="site-footer" role="contentinfo">
    <div class="footer-content">
        <!-- Company Information -->
        <section class="footer-section">
            <h3>About Our Company</h3>
            <p>We're a leading web development agency specializing in modern, accessible, and performant websites.</p>
            <address>
                123 Web Street<br>
                Digital City, DC 12345<br>
                Phone: <a href="tel:+1234567890">(123) 456-7890</a><br>
                Email: <a href="mailto:info@example.com">info@example.com</a>
            </address>
        </section>

        <!-- Quick Links -->
        <section class="footer-section">
            <h3>Quick Links</h3>
            <nav aria-label="Footer navigation">
                <ul>
                    <li><a href="/services">Services</a></li>
                    <li><a href="/portfolio">Portfolio</a></li>
                    <li><a href="/blog">Blog</a></li>
                    <li><a href="/careers">Careers</a></li>
                    <li><a href="/contact">Contact</a></li>
                </ul>
            </nav>
        </section>

        <!-- Social Media -->
        <section class="footer-section">
            <h3>Follow Us</h3>
            <nav aria-label="Social media links">
                <ul class="social-links">
                    <li><a href="https://facebook.com/company" target="_blank" rel="noopener">Facebook</a></li>
                    <li><a href="https://twitter.com/company" target="_blank" rel="noopener">Twitter</a></li>
                    <li><a href="https://linkedin.com/company" target="_blank" rel="noopener">LinkedIn</a></li>
                    <li><a href="https://github.com/company" target="_blank" rel="noopener">GitHub</a></li>
                </ul>
            </nav>
        </section>

        <!-- Newsletter Signup -->
        <section class="footer-section">
            <h3>Stay Updated</h3>
            <form class="newsletter-form">
                <label for="newsletter-email">Email address:</label>
                <input type="email" id="newsletter-email" name="email" placeholder="Enter your email" required>
                <button type="submit">Subscribe</button>
            </form>
            <p class="privacy-note">
                <small>We respect your privacy. Unsubscribe at any time.</small>
            </p>
        </section>
    </div>

    <!-- Copyright and Legal -->
    <div class="footer-bottom">
        <div class="copyright">
            <p>&copy; 2023 Your Company Name. All rights reserved.</p>
        </div>
        <nav aria-label="Legal links">
            <ul class="legal-links">
                <li><a href="/privacy">Privacy Policy</a></li>
                <li><a href="/terms">Terms of Service</a></li>
                <li><a href="/accessibility">Accessibility Statement</a></li>
            </ul>
        </nav>
    </div>
</footer>

<!-- Article Footer -->
<article>
    <header>
        <h1>Advanced CSS Techniques</h1>
        <time datetime="2023-10-15">October 15, 2023</time>
    </header>

    <div class="article-content">
        <!-- Article content -->
    </div>

    <footer class="article-footer">
        <div class="article-meta">
            <div class="author-info">
                <img src="author.jpg" alt="Author photo" class="author-avatar">
                <div class="author-details">
                    <h3>Jane Smith</h3>
                    <p>Senior Frontend Developer with 8 years of experience in modern web technologies.</p>
                    <a href="/authors/jane-smith">View all articles by Jane</a>
                </div>
            </div>

            <div class="article-stats">
                <span class="reading-time">8 min read</span>
                <span class="view-count">1,234 views</span>
                <span class="last-updated">
                    Last updated: <time datetime="2023-10-16">October 16, 2023</time>
                </span>
            </div>
        </div>

        <div class="article-actions">
            <div class="share-buttons">
                <h4>Share this article:</h4>
                <button class="share-btn twitter">Share on Twitter</button>
                <button class="share-btn facebook">Share on Facebook</button>
                <button class="share-btn linkedin">Share on LinkedIn</button>
            </div>

            <div class="feedback">
                <h4>Was this helpful?</h4>
                <button class="feedback-btn positive">👍 Yes</button>
                <button class="feedback-btn negative">👎 No</button>
            </div>
        </div>

        <div class="related-content">
            <h4>Related Articles:</h4>
            <ul>
                <li><a href="/articles/css-grid">Mastering CSS Grid</a></li>
                <li><a href="/articles/flexbox">Complete Flexbox Guide</a></li>
                <li><a href="/articles/responsive-design">Responsive Design Principles</a></li>
            </ul>
        </div>
    </footer>
</article>

<!-- Section Footer -->
<section class="services-section">
    <header>
        <h2>Our Services</h2>
        <p>We offer comprehensive web development solutions.</p>
    </header>

    <div class="services-grid">
        <!-- Services content -->
    </div>

    <footer class="section-footer">
        <p class="section-cta">
            <strong>Ready to get started?</strong>
            <a href="/contact" class="cta-button">Contact us today</a>
        </p>
        <p class="section-note">
            <small>All services include free consultation and 30-day support.</small>
        </p>
    </footer>
</section>
```

---

## 🏁 **Summary and Best Practices**

### **HTML5 Semantic Elements Checklist**
- [ ] **Document Structure** - Use `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
- [ ] **Proper Nesting** - Understand hierarchical relationships between elements
- [ ] **Accessibility** - Include appropriate ARIA labels and roles when needed
- [ ] **SEO Optimization** - Use semantic elements to improve search engine understanding
- [ ] **Content Meaning** - Choose elements based on content purpose, not visual appearance
- [ ] **Validation** - Ensure HTML5 markup validates and follows standards
- [ ] **Progressive Enhancement** - Structure works without CSS and JavaScript
- [ ] **Cross-Browser Testing** - Verify semantic elements work across all browsers

### **Key Principles**
1. **Semantic First** - Choose elements based on meaning, not appearance
2. **Accessibility Always** - Ensure content is accessible to all users
3. **Hierarchical Structure** - Create logical content flow and relationships
4. **Standards Compliance** - Follow HTML5 specification and best practices
5. **Performance Conscious** - Use semantic elements to improve page performance
6. **SEO Friendly** - Structure content for better search engine indexing
7. **Future-Proof** - Use modern standards that evolve with the web

### **Common Mistakes to Avoid**
- Using `<div>` when semantic elements are more appropriate
- Incorrect nesting of sectioning elements
- Missing or improper heading hierarchy
- Overusing `<section>` and `<article>` elements
- Ignoring accessibility attributes and roles
- Styling-driven element choices instead of semantic meaning

---

**Master HTML5 semantic elements to build accessible, SEO-friendly, and future-proof websites! 🏷️**

---

**[← Previous: Lists & Tables](../05-Lists-Tables/README.md)** | **[Next: Apple Terms Project →](../07-Apple-Terms-Project/README.md)**

---

*Structure with meaning and purpose! 🎯*