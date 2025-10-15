# HTML - Basics to Advanced

> Master the foundation of web development

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [What is HTML?](#what-is-html)
2. [HTML Basics](#basics)
3. [Semantic HTML](#semantic-html)
4. [Forms & Input](#forms)
5. [Tables](#tables)
6. [Multimedia](#multimedia)
7. [Best Practices](#best-practices)
8. [Interview Questions](#interview-questions)

---

## What is HTML?

**HTML (HyperText Markup Language)** is the standard markup language for creating web pages.

- **Structure**: Defines the structure of web content
- **Not a programming language**: It's a markup language
- **Works with**: CSS (styling) and JavaScript (behavior)

---

## Basics

### Basic Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Webpage</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

**Key Elements:**
- `<!DOCTYPE html>`: Declares HTML5 document
- `<html>`: Root element
- `<head>`: Contains metadata
- `<body>`: Contains visible content

### Common Tags

#### Headings
```html
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Sub-subheading</h3>
<!-- h1 to h6 available -->
```

#### Paragraphs & Text
```html
<p>This is a paragraph.</p>
<br> <!-- Line break -->
<hr> <!-- Horizontal rule -->
<strong>Bold text</strong>
<em>Italic text</em>
<mark>Highlighted text</mark>
```

#### Links
```html
<a href="https://google.com">Visit Google</a>
<a href="https://google.com" target="_blank">Open in new tab</a>
<a href="#section-id">Jump to section</a>
<a href="mailto:email@example.com">Send email</a>
```

#### Images
```html
<img src="image.jpg" alt="Description of image">
<img src="path/to/image.png" alt="Logo" width="300" height="200">
```

#### Lists
```html
<!-- Unordered List -->
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>

<!-- Ordered List -->
<ol>
    <li>First</li>
    <li>Second</li>
    <li>Third</li>
</ol>

<!-- Description List -->
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
</dl>
```

#### Divs & Spans
```html
<div>Block-level container</div>
<span>Inline container</span>
```

---

## Semantic HTML

Use meaningful tags instead of generic `<div>` and `<span>`.

### Why Semantic HTML?
- ✅ Better SEO (search engines understand structure)
- ✅ Accessibility (screen readers)
- ✅ Cleaner, more maintainable code

### Semantic Tags

```html
<header>
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
        </ul>
    </nav>
</header>

<main>
    <article>
        <h1>Article Title</h1>
        <p>Article content...</p>
    </article>
    
    <section>
        <h2>Section Title</h2>
        <p>Section content...</p>
    </section>
    
    <aside>
        <p>Sidebar content</p>
    </aside>
</main>

<footer>
    <p>&copy; 2025 Your Name</p>
</footer>
```

**Common Semantic Tags:**
- `<header>`: Header of page or section
- `<nav>`: Navigation links
- `<main>`: Main content
- `<article>`: Self-contained content
- `<section>`: Thematic grouping
- `<aside>`: Sidebar content
- `<footer>`: Footer of page or section
- `<figure>` & `<figcaption>`: Images with captions

---

## Forms

### Basic Form

```html
<form action="/submit" method="POST">
    <!-- Text Input -->
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>
    
    <!-- Email Input -->
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <!-- Password Input -->
    <label for="password">Password:</label>
    <input type="password" id="password" name="password" minlength="8">
    
    <!-- Textarea -->
    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="4"></textarea>
    
    <!-- Submit Button -->
    <button type="submit">Submit</button>
</form>
```

### Input Types

```html
<!-- Common Input Types -->
<input type="text" placeholder="Enter text">
<input type="email" placeholder="email@example.com">
<input type="password" placeholder="Password">
<input type="number" min="1" max="100">
<input type="date">
<input type="time">
<input type="color">
<input type="file">
<input type="checkbox" id="agree" name="agree">
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
```

### Select & Options

```html
<label for="country">Country:</label>
<select id="country" name="country">
    <option value="">Select a country</option>
    <option value="usa">United States</option>
    <option value="uk">United Kingdom</option>
    <option value="india">India</option>
</select>
```

### Form Attributes

```html
<input type="text" 
       name="username" 
       placeholder="Username"
       required 
       minlength="3"
       maxlength="20"
       pattern="[A-Za-z0-9]+"
       autocomplete="off">
```

---

## Tables

```html
<table>
    <caption>Employee Data</caption>
    <thead>
        <tr>
            <th>Name</th>
            <th>Position</th>
            <th>Salary</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>John Doe</td>
            <td>Developer</td>
            <td>$80,000</td>
        </tr>
        <tr>
            <td>Jane Smith</td>
            <td>Designer</td>
            <td>$75,000</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">Total</td>
            <td>$155,000</td>
        </tr>
    </tfoot>
</table>
```

---

## Multimedia

### Images
```html
<img src="photo.jpg" alt="Description" loading="lazy">
<picture>
    <source media="(min-width: 800px)" srcset="large.jpg">
    <source media="(min-width: 400px)" srcset="medium.jpg">
    <img src="small.jpg" alt="Responsive image">
</picture>
```

### Video
```html
<video width="640" height="360" controls>
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Your browser doesn't support video.
</video>
```

### Audio
```html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Your browser doesn't support audio.
</audio>
```

### Iframe
```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID" 
        width="560" 
        height="315" 
        frameborder="0" 
        allowfullscreen>
</iframe>
```

---

## Best Practices

### 1. Always Use DOCTYPE
```html
<!DOCTYPE html>
```

### 2. Use Semantic HTML
❌ Bad:
```html
<div class="header">
    <div class="nav">...</div>
</div>
```

✅ Good:
```html
<header>
    <nav>...</nav>
</header>
```

### 3. Include Alt Text for Images
```html
<img src="logo.png" alt="Company Logo">
```

### 4. Use Labels with Form Inputs
```html
<label for="email">Email:</label>
<input type="email" id="email" name="email">
```

### 5. Proper Heading Hierarchy
```html
<h1>Main Title</h1>
  <h2>Section 1</h2>
    <h3>Subsection 1.1</h3>
  <h2>Section 2</h2>
```

### 6. Use Meta Tags
```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Page description">
    <meta name="keywords" content="html, web, development">
</head>
```

### 7. Validate Your HTML
Use [W3C Validator](https://validator.w3.org/)

---

## Interview Questions

### Basic Questions

**Q1: What is HTML?**
```
HTML (HyperText Markup Language) is the standard markup language 
for creating web pages. It describes the structure of web pages 
using markup tags.
```

**Q2: What's the difference between HTML and HTML5?**
```
HTML5 is the latest version of HTML with new features:
- Semantic elements (<header>, <footer>, <article>, etc.)
- New form input types (email, date, color, etc.)
- Video and Audio support without plugins
- Canvas and SVG for graphics
- Local storage (localStorage, sessionStorage)
- Geolocation API
```

**Q3: What are semantic tags?**
```
Semantic tags clearly describe their meaning to both the browser 
and developer. Examples: <header>, <nav>, <main>, <article>, 
<section>, <aside>, <footer>.

Benefits:
- Better SEO
- Improved accessibility
- Easier to read and maintain
```

**Q4: Difference between `<div>` and `<span>`?**
```
<div>: Block-level element (starts on new line, takes full width)
<span>: Inline element (stays in line, takes only necessary width)
```

**Q5: What is the purpose of DOCTYPE?**
```
<!DOCTYPE html> tells the browser which version of HTML the page 
is written in. In HTML5, it's simply <!DOCTYPE html>.
```

**Q6: Difference between `<script>`, `<script async>`, and `<script defer>`?**
```
<script>: Blocks HTML parsing until script downloads and executes
<script async>: Downloads in parallel, executes as soon as available
<script defer>: Downloads in parallel, executes after HTML parsing
```

**Q7: What are data attributes?**
```html
Custom attributes to store data in HTML elements:
<div data-user-id="12345" data-role="admin">User Info</div>

Access in JavaScript:
const userId = element.dataset.userId; // "12345"
```

**Q8: What is the difference between `<strong>` and `<b>`, `<em>` and `<i>`?**
```
<strong> and <em> are semantic (meaningful), 
<b> and <i> are presentational (just styling)

<strong>: Important text (semantic)
<b>: Bold text (presentational)
<em>: Emphasized text (semantic)
<i>: Italic text (presentational)
```

**Q9: How do you make a webpage responsive?**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Q10: What is accessibility in HTML?**
```
Making websites usable for everyone, including people with 
disabilities. Best practices:
- Use semantic HTML
- Add alt text to images
- Use proper heading hierarchy
- Associate labels with form inputs
- Ensure keyboard navigation
- Use ARIA attributes when needed
```

### Advanced Questions

**Q11: What are Web Components?**
```
Reusable custom elements with encapsulated functionality:
- Custom Elements
- Shadow DOM
- HTML Templates
```

**Q12: Explain localStorage vs sessionStorage vs cookies**
```
localStorage: Persistent storage (no expiration), 5-10MB
sessionStorage: Tab-specific storage (clears on tab close), 5-10MB
cookies: Sent with every HTTP request, 4KB, can set expiration

Use localStorage for: User preferences, cached data
Use sessionStorage for: Temporary session data
Use cookies for: Authentication tokens (set as httpOnly)
```

**Q13: What is the purpose of `<meta>` tags?**
```html
Provide metadata about the HTML document:

<meta charset="UTF-8">
<meta name="description" content="Page description for SEO">
<meta name="keywords" content="HTML, CSS, JavaScript">
<meta name="author" content="Your Name">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Open Graph for social media -->
<meta property="og:title" content="Page Title">
<meta property="og:image" content="image.jpg">
```

**Q14: How would you optimize a website's performance?**
```
HTML-specific optimizations:
- Minimize HTTP requests
- Use lazy loading for images
- Defer non-critical JavaScript
- Minify HTML/CSS/JS
- Use CDN for static assets
- Optimize images (WebP format)
- Use semantic HTML for better SEO
```

**Q15: What is the difference between `id` and `class`?**
```
id: Unique identifier (use once per page)
    <div id="header"></div>
    CSS: #header { }
    JS: document.getElementById('header')

class: Reusable (can use multiple times)
    <div class="card"></div>
    CSS: .card { }
    JS: document.getElementsByClassName('card')
```

---

## Practice Exercises

### Exercise 1: Create a Resume Page
Build a complete resume with:
- Header with your name
- Navigation links
- About section
- Skills section (use lists)
- Contact form

### Exercise 2: Build a Product Card
Create a product card with:
- Product image
- Title and description
- Price
- "Add to Cart" button

### Exercise 3: Registration Form
Build a form with:
- Name, email, password fields
- Date of birth
- Gender (radio buttons)
- Country (dropdown)
- Terms checkbox
- Submit button

---

## Resources

- [MDN HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [W3C HTML Validator](https://validator.w3.org/)
- [HTML5 Specification](https://html.spec.whatwg.org/)
- [Can I Use](https://caniuse.com/) - Browser compatibility

---

**Next Step**: [CSS Basics to Advanced](./css.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

