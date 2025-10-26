# 🍎 Apple Terms Project - Professional Terms & Conditions Page

## 📋 **Overview**
The Apple Terms Project is a comprehensive hands-on exercise where you'll recreate Apple's Terms and Conditions page using semantic HTML5 markup. This project challenges you to apply everything you've learned about HTML structure, semantic elements, accessibility, and professional web development practices. By recreating a real-world, complex document structure, you'll gain valuable experience in handling large-scale content organization and professional-grade markup.

### **Why This Project Matters**
- **Real-World Application** - Work with actual enterprise-level content structure
- **Semantic Mastery** - Apply HTML5 semantic elements in complex scenarios
- **Accessibility Practice** - Create inclusive content for all users
- **Professional Standards** - Learn industry-standard markup practices
- **Content Organization** - Master hierarchical document structure
- **Legal Document Markup** - Understand how to structure formal documents

---

## 🎯 **Learning Objectives**

By completing this project, you will:
- **Apply Semantic HTML5** - Use proper sectioning and content elements throughout
- **Create Document Hierarchy** - Implement logical heading structure and content flow
- **Implement Accessibility** - Include ARIA labels, proper navigation, and screen reader support
- **Handle Complex Content** - Organize lengthy legal documents with clear structure
- **Build Navigation Systems** - Create table of contents and section navigation
- **Optimize for SEO** - Structure content for search engine understanding
- **Follow Best Practices** - Apply professional HTML5 coding standards
- **Test and Validate** - Ensure markup meets accessibility and HTML5 standards

---

## 📁 **Project Structure**

### **Required Files**
```
07-Apple-Terms-Project/
├── index.html              # Main terms page
├── css/
│   └── styles.css          # Basic styling (optional)
├── assets/
│   ├── apple-logo.png      # Apple logo image
│   └── icons/              # Various section icons
├── sections/
│   ├── privacy.html        # Privacy policy section
│   ├── usage.html          # Usage guidelines
│   └── support.html        # Support information
└── README.md               # This file
```

### **Content Sections to Include**
1. **Header & Navigation** - Site header with logo and main navigation
2. **Document Title** - Clear title and effective date
3. **Table of Contents** - Navigable section links
4. **Terms Overview** - Introduction and scope
5. **User Responsibilities** - Account and usage requirements
6. **Privacy Policy** - Data collection and usage terms
7. **Content Guidelines** - Acceptable use policies
8. **Payment Terms** - Billing and subscription information
9. **Intellectual Property** - Copyright and trademark information
10. **Limitation of Liability** - Legal disclaimers
11. **Governing Law** - Jurisdiction and legal framework
12. **Contact Information** - Support and legal contact details
13. **Footer** - Copyright and additional links

---

## 🔨 **Implementation Guide**

### **1. Document Structure Foundation**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Apple Terms and Conditions - Legal terms for Apple services and products">
    <meta name="author" content="Apple Inc.">
    <title>Apple Terms and Conditions | Apple</title>

    <!-- Favicon and Apple Touch Icons -->
    <link rel="icon" type="image/x-icon" href="/favicon.ico">
    <link rel="apple-touch-icon" href="/apple-touch-icon.png">

    <!-- Basic Styling (Optional) -->
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="skip-link">Skip to main content</a>

    <!-- Site Header -->
    <header role="banner">
        <!-- Header content -->
    </header>

    <!-- Main Navigation -->
    <nav role="navigation" aria-label="Main navigation">
        <!-- Navigation content -->
    </nav>

    <!-- Main Content -->
    <main id="main-content" role="main">
        <!-- Terms content -->
    </main>

    <!-- Site Footer -->
    <footer role="contentinfo">
        <!-- Footer content -->
    </footer>
</body>
</html>
```

### **2. Header Implementation**

```html
<header class="site-header" role="banner">
    <div class="header-container">
        <!-- Apple Logo and Site Title -->
        <div class="site-branding">
            <img src="assets/apple-logo.png" alt="Apple" class="logo">
            <h1 class="site-title">
                <a href="/" aria-label="Apple homepage">Apple</a>
            </h1>
        </div>

        <!-- Primary Navigation -->
        <nav role="navigation" aria-label="Primary navigation">
            <ul class="main-nav">
                <li><a href="/mac">Mac</a></li>
                <li><a href="/ipad">iPad</a></li>
                <li><a href="/iphone">iPhone</a></li>
                <li><a href="/watch">Watch</a></li>
                <li><a href="/tv">TV</a></li>
                <li><a href="/music">Music</a></li>
                <li><a href="/support">Support</a></li>
            </ul>
        </nav>

        <!-- Search and User Actions -->
        <div class="header-actions">
            <form role="search" class="search-form">
                <label for="search" class="sr-only">Search Apple.com</label>
                <input type="search" id="search" name="q" placeholder="Search apple.com">
                <button type="submit" aria-label="Submit search">
                    <span class="search-icon" aria-hidden="true">🔍</span>
                </button>
            </form>

            <a href="/bag" class="shopping-bag" aria-label="Shopping bag">
                <span class="bag-icon" aria-hidden="true">🛍️</span>
            </a>
        </div>
    </div>
</header>
```

### **3. Main Content Structure**

```html
<main id="main-content" role="main">
    <!-- Document Header -->
    <header class="document-header">
        <h1>Apple Terms and Conditions</h1>
        <p class="document-meta">
            <time datetime="2023-10-15">Effective Date: October 15, 2023</time>
            <span class="separator">|</span>
            <span class="last-updated">Last Updated: <time datetime="2023-10-15">October 15, 2023</time></span>
        </p>
        <p class="document-summary">
            These terms and conditions outline the rules and regulations for the use of Apple's products and services.
        </p>
    </header>

    <!-- Table of Contents -->
    <nav aria-label="Table of Contents" class="table-of-contents">
        <h2>Table of Contents</h2>
        <ol>
            <li><a href="#overview">Overview and Acceptance</a></li>
            <li><a href="#definitions">Definitions</a></li>
            <li><a href="#account-requirements">Account Requirements</a></li>
            <li><a href="#user-responsibilities">User Responsibilities</a></li>
            <li><a href="#privacy-policy">Privacy Policy</a></li>
            <li><a href="#content-guidelines">Content Guidelines</a></li>
            <li><a href="#payment-terms">Payment Terms</a></li>
            <li><a href="#intellectual-property">Intellectual Property</a></li>
            <li><a href="#limitation-liability">Limitation of Liability</a></li>
            <li><a href="#governing-law">Governing Law</a></li>
            <li><a href="#contact-information">Contact Information</a></li>
        </ol>
    </nav>

    <!-- Terms Content Sections -->
    <div class="terms-content">
        <!-- Each section follows this pattern -->
        <section id="overview" aria-labelledby="overview-heading">
            <header>
                <h2 id="overview-heading">1. Overview and Acceptance</h2>
            </header>

            <div class="section-content">
                <p>Welcome to Apple. These terms and conditions ("Terms") govern your use of Apple products and services...</p>

                <section aria-labelledby="acceptance-heading">
                    <h3 id="acceptance-heading">1.1 Acceptance of Terms</h3>
                    <p>By accessing or using any Apple product or service, you agree to be bound by these Terms...</p>
                </section>

                <section aria-labelledby="modifications-heading">
                    <h3 id="modifications-heading">1.2 Modifications to Terms</h3>
                    <p>Apple reserves the right to modify these Terms at any time...</p>
                </section>
            </div>

            <footer class="section-footer">
                <a href="#table-of-contents" class="back-to-top">Back to Table of Contents</a>
            </footer>
        </section>

        <!-- Continue with additional sections... -->
    </div>
</main>
```

### **4. Accessibility Features**

```html
<!-- Screen Reader Navigation -->
<nav aria-label="Section navigation" class="section-nav sr-only">
    <h2>Quick Navigation</h2>
    <ul>
        <li><a href="#main-content">Main content</a></li>
        <li><a href="#table-of-contents">Table of contents</a></li>
        <li><a href="#contact-information">Contact information</a></li>
        <li><a href="#site-footer">Footer</a></li>
    </ul>
</nav>

<!-- Accessible Data Tables -->
<section id="payment-terms" aria-labelledby="payment-heading">
    <h2 id="payment-heading">7. Payment Terms</h2>

    <table role="table" aria-label="Subscription pricing and terms">
        <caption>Apple Service Subscription Pricing</caption>
        <thead>
            <tr>
                <th scope="col">Service</th>
                <th scope="col">Monthly Price</th>
                <th scope="col">Annual Price</th>
                <th scope="col">Free Trial</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <th scope="row">Apple Music</th>
                <td>$9.99</td>
                <td>$99.99</td>
                <td>1 month</td>
            </tr>
            <tr>
                <th scope="row">iCloud+</th>
                <td>$0.99 - $9.99</td>
                <td>$9.99 - $99.99</td>
                <td>None</td>
            </tr>
            <tr>
                <th scope="row">Apple TV+</th>
                <td>$6.99</td>
                <td>$69.99</td>
                <td>7 days</td>
            </tr>
        </tbody>
    </table>
</section>

<!-- Accessible Form Elements -->
<section id="contact-form" aria-labelledby="contact-heading">
    <h2 id="contact-heading">Contact Us</h2>

    <form method="post" action="/contact" aria-describedby="form-description">
        <p id="form-description">
            Use this form to contact Apple legal department regarding these terms and conditions.
        </p>

        <fieldset>
            <legend>Contact Information</legend>

            <div class="form-group">
                <label for="full-name">Full Name *</label>
                <input type="text" id="full-name" name="fullName" required aria-describedby="name-help">
                <small id="name-help">Enter your full legal name</small>
            </div>

            <div class="form-group">
                <label for="email">Email Address *</label>
                <input type="email" id="email" name="email" required aria-describedby="email-help">
                <small id="email-help">We'll use this to respond to your inquiry</small>
            </div>

            <div class="form-group">
                <label for="inquiry-type">Type of Inquiry</label>
                <select id="inquiry-type" name="inquiryType" aria-describedby="inquiry-help">
                    <option value="">Select an option</option>
                    <option value="terms">Terms and Conditions</option>
                    <option value="privacy">Privacy Policy</option>
                    <option value="billing">Billing Issues</option>
                    <option value="other">Other Legal Matter</option>
                </select>
                <small id="inquiry-help">Choose the category that best describes your inquiry</small>
            </div>

            <div class="form-group">
                <label for="message">Message *</label>
                <textarea id="message" name="message" rows="5" required aria-describedby="message-help"></textarea>
                <small id="message-help">Please provide detailed information about your inquiry</small>
            </div>
        </fieldset>

        <fieldset>
            <legend>Preferences</legend>

            <div class="checkbox-group">
                <input type="checkbox" id="updates" name="updates" value="yes">
                <label for="updates">
                    I would like to receive updates about changes to Apple's terms and conditions
                </label>
            </div>

            <div class="checkbox-group">
                <input type="checkbox" id="privacy-consent" name="privacyConsent" value="yes" required>
                <label for="privacy-consent">
                    I have read and agree to Apple's Privacy Policy *
                </label>
            </div>
        </fieldset>

        <div class="form-actions">
            <button type="submit" class="submit-button">Send Message</button>
            <button type="reset" class="reset-button">Clear Form</button>
        </div>
    </form>
</section>
```

### **5. Footer Implementation**

```html
<footer class="site-footer" role="contentinfo">
    <div class="footer-container">
        <!-- Footer Navigation -->
        <nav aria-label="Footer navigation">
            <div class="footer-section">
                <h3>Shop and Learn</h3>
                <ul>
                    <li><a href="/mac">Mac</a></li>
                    <li><a href="/ipad">iPad</a></li>
                    <li><a href="/iphone">iPhone</a></li>
                    <li><a href="/watch">Watch</a></li>
                    <li><a href="/tv">TV</a></li>
                </ul>
            </div>

            <div class="footer-section">
                <h3>Services</h3>
                <ul>
                    <li><a href="/apple-music">Apple Music</a></li>
                    <li><a href="/apple-tv-plus">Apple TV+</a></li>
                    <li><a href="/icloud">iCloud</a></li>
                    <li><a href="/apple-arcade">Apple Arcade</a></li>
                </ul>
            </div>

            <div class="footer-section">
                <h3>Account</h3>
                <ul>
                    <li><a href="/account">Manage Your Apple ID</a></li>
                    <li><a href="/account/billing">Apple Store Account</a></li>
                    <li><a href="/icloud">iCloud.com</a></li>
                </ul>
            </div>

            <div class="footer-section">
                <h3>Apple Store</h3>
                <ul>
                    <li><a href="/retail">Find a Store</a></li>
                    <li><a href="/shop/browse/open_box">Refurbished</a></li>
                    <li><a href="/shop/trade-in">Trade In</a></li>
                    <li><a href="/shop/browse/financing">Financing</a></li>
                </ul>
            </div>
        </nav>

        <!-- Legal and Contact Information -->
        <div class="footer-legal">
            <div class="contact-info">
                <h3>Contact Apple</h3>
                <address>
                    Apple Inc.<br>
                    One Apple Park Way<br>
                    Cupertino, CA 95014<br>
                    <a href="tel:1-800-275-2273">(800) APL-CARE</a>
                </address>
            </div>

            <div class="legal-links">
                <h3>Legal</h3>
                <ul>
                    <li><a href="/legal/privacy">Privacy Policy</a></li>
                    <li><a href="/legal/internet-services/terms/site.html">Terms of Use</a></li>
                    <li><a href="/legal/sales-support">Sales and Refunds</a></li>
                    <li><a href="/sitemap">Site Map</a></li>
                </ul>
            </div>
        </div>

        <!-- Copyright and Region -->
        <div class="footer-bottom">
            <div class="copyright">
                <p>
                    Copyright © 2023 Apple Inc. All rights reserved.
                    <a href="/legal/privacy/en-ww/">Privacy Policy</a> |
                    <a href="/legal/internet-services/terms/site.html">Terms of Use</a> |
                    <a href="/choose-country-region/">United States</a>
                </p>
            </div>

            <div class="region-selector">
                <button type="button" aria-label="Change country or region" class="region-button">
                    🇺🇸 United States
                </button>
            </div>
        </div>
    </div>
</footer>
```

---

## ✅ **Project Requirements**

### **Technical Requirements**
- [ ] **Valid HTML5** - All markup must validate using W3C validator
- [ ] **Semantic Elements** - Use appropriate HTML5 semantic tags throughout
- [ ] **Accessibility** - WCAG 2.1 AA compliance for all interactive elements
- [ ] **Navigation** - Functional table of contents and section navigation
- [ ] **Cross-Browser** - Works in all modern browsers (Chrome, Firefox, Safari, Edge)
- [ ] **Mobile-Friendly** - Responsive viewport meta tag and structure
- [ ] **Performance** - Optimized images and efficient markup structure

### **Content Requirements**
- [ ] **Complete Sections** - All 11 major sections with realistic content
- [ ] **Legal Language** - Professional, formal tone appropriate for legal documents
- [ ] **Accurate Information** - Research actual Apple terms for realistic content
- [ ] **Proper Citations** - Reference actual Apple policies where appropriate
- [ ] **Contact Information** - Realistic contact details and support options
- [ ] **Effective Dates** - Include proper date formatting and version information

### **Accessibility Requirements**
- [ ] **Screen Reader Support** - Proper heading hierarchy and ARIA labels
- [ ] **Keyboard Navigation** - All interactive elements accessible via keyboard
- [ ] **Skip Links** - Navigation shortcuts for assistive technology users
- [ ] **Alternative Text** - Descriptive alt text for all images
- [ ] **Color Contrast** - Sufficient contrast ratios for all text
- [ ] **Focus Indicators** - Visible focus states for all interactive elements

---

## 🧪 **Testing and Validation**

### **HTML Validation**
```bash
# Use W3C Markup Validator
https://validator.w3.org/

# Or validate locally with HTML5 validator
npm install -g html5-validator
html5-validator --root=. --format=text
```

### **Accessibility Testing**
```bash
# Use WAVE Web Accessibility Evaluator
https://wave.webaim.org/

# Or use axe accessibility checker
npm install -g axe-cli
axe index.html
```

### **Performance Testing**
```bash
# Use Google PageSpeed Insights
https://pagespeed.web.dev/

# Or Lighthouse CLI
npm install -g lighthouse
lighthouse index.html --output html --output-path ./report.html
```

### **Cross-Browser Testing Checklist**
- [ ] Chrome (latest version)
- [ ] Firefox (latest version)
- [ ] Safari (latest version)
- [ ] Microsoft Edge (latest version)
- [ ] Mobile browsers (iOS Safari, Chrome Mobile)

---

## 🏁 **Submission Guidelines**

### **File Organization**
```
07-Apple-Terms-Project/
├── index.html              # Main terms page (required)
├── css/
│   └── styles.css          # Basic styling (optional)
├── assets/
│   ├── apple-logo.png      # Logo and images
│   └── icons/
├── validation/
│   ├── html-validation.png # W3C validation screenshot
│   ├── accessibility.png   # WAVE validation screenshot
│   └── lighthouse.png      # Lighthouse score screenshot
├── screenshots/
│   ├── desktop-view.png    # Desktop screenshot
│   ├── tablet-view.png     # Tablet screenshot
│   └── mobile-view.png     # Mobile screenshot
└── README.md               # Project documentation
```

### **Documentation Requirements**
Create a project README that includes:
- **Project Description** - Overview of what you built
- **Features Implemented** - List of HTML5 features used
- **Accessibility Features** - Accessibility enhancements included
- **Validation Results** - Screenshots of validation tests
- **Browser Testing** - Confirmation of cross-browser compatibility
- **Challenges Faced** - Problems encountered and solutions found
- **Future Improvements** - Ideas for enhancing the project

### **Code Quality Standards**
- **Indentation** - Consistent 2-space indentation
- **Comments** - Clear comments explaining complex sections
- **Naming** - Semantic, descriptive class and ID names
- **Organization** - Logical structure and grouping of elements
- **Validation** - All code passes HTML5 and accessibility validation

---

## 🏆 **Success Criteria**

### **Basic Success (Passing Grade)**
- Valid HTML5 markup with no errors
- Complete content for all required sections
- Proper use of semantic HTML5 elements
- Basic accessibility features implemented
- Functional navigation and table of contents

### **Advanced Success (Excellent Grade)**
- Perfect accessibility compliance (WCAG 2.1 AA)
- Outstanding semantic markup and document structure
- Creative use of HTML5 features and elements
- Professional-quality content and presentation
- Comprehensive testing and validation documentation
- Innovative accessibility enhancements
- Performance optimizations and best practices

---

**Build a professional-grade legal document with HTML5 semantic markup! 🍎**

---

**[← Previous: HTML5 Tags](../06-HTML5-Tags/README.md)** | **[Next: Conclusion →](../08-Conclusion/README.md)**

---

*Create real-world, professional web documents! 📄*