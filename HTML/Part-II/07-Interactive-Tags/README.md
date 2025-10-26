# 2.7 Interactive Elements (Forms, Video, Iframe)

Master the creation of interactive web experiences through forms, multimedia content, and embedded elements.

## 🎯 Learning Objectives

By the end of this section, you will:
- Build functional, accessible HTML forms
- Integrate video content with proper fallbacks
- Use iframes safely and responsively
- Understand form validation and user experience
- Implement multimedia best practices

## 📝 HTML Forms

Forms are the primary way users interact with websites, from contact forms to search boxes to registration pages.

### Basic Form Structure

```html
<form action="/submit" method="post">
  <div>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required>
  </div>

  <div>
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
  </div>

  <button type="submit">Submit</button>
</form>
```

### Essential Form Elements

#### Input Types
```html
<!-- Text inputs -->
<input type="text" name="name" placeholder="Full Name">
<input type="email" name="email" placeholder="email@example.com">
<input type="password" name="password">
<input type="tel" name="phone" placeholder="(555) 123-4567">
<input type="url" name="website" placeholder="https://example.com">

<!-- Numbers and dates -->
<input type="number" name="age" min="18" max="100">
<input type="date" name="birthday">
<input type="time" name="appointment">

<!-- Selections -->
<input type="checkbox" name="newsletter" id="newsletter">
<input type="radio" name="gender" value="male" id="male">
<input type="radio" name="gender" value="female" id="female">

<!-- File uploads -->
<input type="file" name="resume" accept=".pdf,.doc,.docx">
<input type="file" name="photos" multiple accept="image/*">
```

#### Select Dropdowns
```html
<label for="country">Country:</label>
<select id="country" name="country" required>
  <option value="">Choose a country</option>
  <option value="us">United States</option>
  <option value="ca">Canada</option>
  <option value="uk">United Kingdom</option>
  <option value="au">Australia</option>
</select>
```

#### Text Areas
```html
<label for="message">Message:</label>
<textarea id="message" name="message" rows="5" cols="50"
          placeholder="Enter your message here..." required></textarea>
```

#### Fieldsets and Legends
```html
<form>
  <fieldset>
    <legend>Personal Information</legend>
    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="fname">

    <label for="lname">Last Name:</label>
    <input type="text" id="lname" name="lname">
  </fieldset>

  <fieldset>
    <legend>Contact Preferences</legend>
    <input type="checkbox" id="email-updates" name="contact" value="email">
    <label for="email-updates">Email updates</label>

    <input type="checkbox" id="sms-updates" name="contact" value="sms">
    <label for="sms-updates">SMS updates</label>
  </fieldset>
</form>
```

### Form Validation

#### HTML5 Built-in Validation
```html
<form>
  <!-- Required fields -->
  <input type="text" name="name" required>

  <!-- Pattern validation -->
  <input type="text" name="zipcode" pattern="[0-9]{5}"
         title="5-digit zip code">

  <!-- Min/Max validation -->
  <input type="number" name="age" min="18" max="120">
  <input type="date" name="start" min="2025-01-01">

  <!-- Length validation -->
  <input type="password" name="password" minlength="8" maxlength="20">

  <!-- Custom validation message -->
  <input type="email" name="email" required
         title="Please enter a valid email address">
</form>
```

## 🎬 Video Element

The `<video>` element allows you to embed video content directly in your HTML.

### Basic Video Implementation
```html
<video controls width="800" height="450">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <source src="video.ogg" type="video/ogg">
  <p>Your browser doesn't support video playback.
     <a href="video.mp4">Download the video</a> instead.</p>
</video>
```

### Video Attributes
```html
<video controls
       autoplay
       muted
       loop
       poster="video-thumbnail.jpg"
       preload="metadata"
       width="100%"
       height="auto">
  <source src="video.mp4" type="video/mp4">
  <track src="captions.vtt" kind="subtitles" srclang="en" label="English">
</video>
```

### Responsive Video
```html
<div class="video-container">
  <video controls width="100%" height="auto">
    <source src="responsive-video.mp4" type="video/mp4">
    <source src="responsive-video.webm" type="video/webm">
    Your browser doesn't support the video tag.
  </video>
</div>

<style>
.video-container {
  position: relative;
  width: 100%;
  height: 0;
  padding-bottom: 56.25%; /* 16:9 aspect ratio */
}

.video-container video {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
</style>
```

### Video Best Practices
- Provide multiple format sources for browser compatibility
- Include poster images for better loading experience
- Add captions/subtitles for accessibility
- Use appropriate preload settings
- Consider autoplay policies (most browsers block autoplay with sound)

## 🖼️ Iframe Element

Iframes allow you to embed external content within your page.

### Basic Iframe Usage
```html
<iframe src="https://www.example.com"
        width="800"
        height="600"
        title="Example website">
</iframe>
```

### Common Iframe Use Cases

#### Embedding Maps
```html
<iframe src="https://www.google.com/maps/embed?pb=..."
        width="100%"
        height="300"
        style="border:0;"
        allowfullscreen=""
        loading="lazy"
        title="Our location on Google Maps">
</iframe>
```

#### Embedding YouTube Videos
```html
<iframe width="560"
        height="315"
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="YouTube video player"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen>
</iframe>
```

#### Embedding Documents
```html
<iframe src="document.pdf"
        width="100%"
        height="600"
        title="PDF Document">
  <p>Your browser doesn't support PDFs.
     <a href="document.pdf">Download the PDF</a>.</p>
</iframe>
```

### Responsive Iframes
```html
<div class="iframe-container">
  <iframe src="https://example.com"
          title="Embedded content">
  </iframe>
</div>

<style>
.iframe-container {
  position: relative;
  width: 100%;
  height: 0;
  padding-bottom: 56.25%; /* 16:9 aspect ratio */
}

.iframe-container iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: 0;
}
</style>
```

### Iframe Security Considerations
```html
<!-- Use sandbox attribute for security -->
<iframe src="untrusted-content.html"
        sandbox="allow-scripts allow-same-origin"
        title="Sandboxed content">
</iframe>

<!-- Prevent clickjacking with CSP headers -->
<iframe src="trusted-content.html"
        loading="lazy"
        title="Trusted external content">
</iframe>
```

## 🛠️ Practical Projects

### Project 1: Complete Contact Form
```html
<form action="/submit-contact" method="post" class="contact-form">
  <h2>Get in Touch</h2>

  <fieldset>
    <legend>Personal Information</legend>

    <div class="form-group">
      <label for="name">Full Name *</label>
      <input type="text" id="name" name="name" required>
    </div>

    <div class="form-group">
      <label for="email">Email Address *</label>
      <input type="email" id="email" name="email" required>
    </div>

    <div class="form-group">
      <label for="phone">Phone Number</label>
      <input type="tel" id="phone" name="phone">
    </div>
  </fieldset>

  <fieldset>
    <legend>Inquiry Details</legend>

    <div class="form-group">
      <label for="subject">Subject *</label>
      <select id="subject" name="subject" required>
        <option value="">Select a subject</option>
        <option value="general">General Inquiry</option>
        <option value="support">Technical Support</option>
        <option value="sales">Sales Question</option>
        <option value="feedback">Feedback</option>
      </select>
    </div>

    <div class="form-group">
      <label for="message">Message *</label>
      <textarea id="message" name="message" rows="6" required
                placeholder="Please describe your inquiry..."></textarea>
    </div>

    <div class="form-group">
      <input type="checkbox" id="newsletter" name="newsletter">
      <label for="newsletter">Subscribe to our newsletter</label>
    </div>
  </fieldset>

  <button type="submit">Send Message</button>
  <button type="reset">Clear Form</button>
</form>
```

### Project 2: Media Gallery Page
```html
<section class="media-gallery">
  <h2>Project Portfolio</h2>

  <article class="project">
    <h3>Project Demo Video</h3>
    <div class="video-container">
      <video controls poster="project-thumbnail.jpg">
        <source src="project-demo.mp4" type="video/mp4">
        <source src="project-demo.webm" type="video/webm">
        <track src="demo-captions.vtt" kind="subtitles" srclang="en" label="English">
        <p>Your browser doesn't support video. <a href="project-demo.mp4">Download video</a></p>
      </video>
    </div>
    <p>Watch our latest project in action, featuring responsive design and smooth animations.</p>
  </article>

  <article class="project">
    <h3>Interactive Prototype</h3>
    <div class="iframe-container">
      <iframe src="https://codepen.io/embed/example"
              title="Interactive prototype"
              loading="lazy">
      </iframe>
    </div>
    <p>Try out the interactive prototype of our web application.</p>
  </article>

  <article class="project">
    <h3>Our Location</h3>
    <div class="iframe-container">
      <iframe src="https://www.google.com/maps/embed?pb=..."
              title="Office location"
              loading="lazy">
      </iframe>
    </div>
    <p>Visit us at our downtown office location.</p>
  </article>
</section>
```

## ♿ Accessibility Best Practices

### Forms
- Always associate labels with form controls
- Use fieldsets and legends for grouped controls
- Provide clear error messages
- Ensure keyboard navigation works properly
- Use appropriate ARIA attributes when needed

### Video
- Provide captions for deaf/hard-of-hearing users
- Include audio descriptions for visually impaired users
- Ensure video controls are keyboard accessible
- Don't autoplay videos with sound

### Iframes
- Always include meaningful title attributes
- Ensure embedded content is accessible
- Provide alternative access to iframe content
- Test keyboard navigation within iframes

## 🔗 Quick Navigation

- [← Previous: 2.6 Image Tags](../06-Image-Tags/README.md)
- [← Back to Part II Overview](../README.md)
- [← Back to Main Curriculum](../../README.md)

## 📚 Additional Resources

- [MDN: HTML Forms](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)
- [MDN: Video Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
- [MDN: Iframe Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe)
- [WebAIM: Creating Accessible Forms](https://webaim.org/techniques/forms/)

---

**Congratulations!** You've completed the HTML curriculum and can now create interactive, accessible web experiences. You're ready to move on to CSS for styling and JavaScript for dynamic functionality!

*Estimated completion time: 3-4 hours*