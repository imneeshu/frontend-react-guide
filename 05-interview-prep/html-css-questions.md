# HTML/CSS Interview Questions

> Essential questions for frontend interviews

[← Back to Roadmap](../learning-roadmap.md)

---

## HTML Questions

### 1. What is HTML? What is HTML5?

**Answer:**
```
HTML (HyperText Markup Language) is the standard markup language
for creating web pages.

HTML5 (2014):
✅ New semantic elements (<header>, <footer>, <article>)
✅ Form input types (email, date, color, etc.)
✅ Audio/Video support without plugins
✅ Canvas for graphics
✅ Local storage (localStorage, sessionStorage)
✅ Geolocation API
✅ Better mobile support
```

### 2. Semantic HTML - What and Why?

**Answer:**
```html
<!-- ❌ Non-semantic -->
<div class="header">
  <div class="nav">...</div>
</div>
<div class="main">...</div>

<!-- ✅ Semantic -->
<header>
  <nav>...</nav>
</header>
<main>...</main>

Why?
✅ Better SEO (search engines understand structure)
✅ Accessibility (screen readers)
✅ Cleaner code (self-documenting)
✅ Easier to maintain

Elements: <header>, <nav>, <main>, <article>, <section>,
<aside>, <footer>, <figure>, <figcaption>
```

### 3. Block vs Inline Elements

**Answer:**
```html
<!-- Block: Start on new line, take full width -->
<div>, <p>, <h1>-<h6>, <ul>, <li>, <section>, <header>

<!-- Inline: Stay in line, take only necessary width -->
<span>, <a>, <img>, <strong>, <em>, <button>

<!-- Inline-block: Inline but can set width/height -->
display: inline-block;
```

### 4. Difference between `<div>` and `<span>`?

**Answer:**
```html
<div>: Block-level container (generic)
- Starts on new line
- Takes full width
- Can contain block and inline elements

<span>: Inline container (generic)
- Stays in line
- Takes only necessary width
- Can only contain inline elements

Use semantic alternatives when possible!
```

### 5. What is DOCTYPE?

**Answer:**
```html
<!DOCTYPE html>

Tells browser which HTML version to use.

HTML5: <!DOCTYPE html>
HTML4: Long, complex declaration

Purpose:
- Prevents "quirks mode"
- Ensures standards mode
- Must be first line in document
```

---

## CSS Questions

### 1. What is CSS? Types of CSS?

**Answer:**
```css
CSS (Cascading Style Sheets) controls presentation of HTML.

3 Types:

1. Inline (not recommended)
<p style="color: red;">Text</p>

2. Internal
<style>
  p { color: red; }
</style>

3. External (best practice)
<link rel="stylesheet" href="styles.css">

Priority: Inline > Internal > External
```

### 2. CSS Selectors and Specificity

**Answer:**
```css
/* Element selector (0,0,1) */
p { color: black; }

/* Class selector (0,1,0) */
.button { color: blue; }

/* ID selector (1,0,0) */
#header { color: red; }

/* Specificity calculation */
Inline style: 1,0,0,0
ID: 0,1,0,0
Class/attribute/pseudo-class: 0,0,1,0
Element/pseudo-element: 0,0,0,1

Example:
#nav .list li { } → 0,1,1,1
.list li { } → 0,0,1,1

Higher specificity wins!
!important overrides all (avoid using)
```

### 3. Box Model

**Answer:**
```css
Every element is a box:

┌─────────────────────┐
│   Margin (outside)  │
│  ┌───────────────┐  │
│  │  Border       │  │
│  │ ┌───────────┐ │  │
│  │ │ Padding   │ │  │
│  │ │┌─────────┐│ │  │
│  │ ││ Content ││ │  │
│  │ │└─────────┘│ │  │
│  │ └───────────┘ │  │
│  └───────────────┘  │
└─────────────────────┘

.box {
  width: 200px;        /* Content */
  padding: 20px;       /* Inside border */
  border: 2px solid;   /* Border */
  margin: 10px;        /* Outside border */
}

Total width = width + padding + border + margin

/* Include padding/border in width */
box-sizing: border-box;
```

### 4. Flexbox

**Answer:**
```css
/* One-dimensional layout (row OR column) */

.container {
  display: flex;
  
  /* Direction */
  flex-direction: row; /* default */
  flex-direction: column;
  
  /* Main axis alignment */
  justify-content: center;
  justify-content: space-between;
  justify-content: space-around;
  
  /* Cross axis alignment */
  align-items: center;
  align-items: flex-start;
  align-items: flex-end;
  
  /* Wrapping */
  flex-wrap: wrap;
  
  /* Gap */
  gap: 20px;
}

.item {
  flex: 1; /* Grow to fill space */
  flex-shrink: 0; /* Don't shrink */
}

Use for: Navigation bars, card layouts, centering content
```

### 5. CSS Grid

**Answer:**
```css
/* Two-dimensional layout (rows AND columns) */

.container {
  display: grid;
  
  /* Columns */
  grid-template-columns: 200px 1fr 200px;
  grid-template-columns: repeat(3, 1fr);
  
  /* Rows */
  grid-template-rows: auto 1fr auto;
  
  /* Gap */
  gap: 20px;
}

.item {
  /* Span columns */
  grid-column: 1 / 3; /* Start 1, end 3 */
  grid-column: span 2; /* Span 2 columns */
  
  /* Span rows */
  grid-row: 1 / 3;
}

/* Responsive grid (no media queries!) */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

Use for: Page layouts, photo galleries, dashboards
```

### 6. Position Property

**Answer:**
```css
/* static: Default, normal flow */
position: static;

/* relative: Relative to normal position */
position: relative;
top: 10px; /* Moves down 10px */

/* absolute: Relative to nearest positioned ancestor */
position: absolute;
top: 0;
right: 0;

/* fixed: Relative to viewport (stays on scroll) */
position: fixed;
top: 0;

/* sticky: Switches between relative and fixed */
position: sticky;
top: 0;

/* z-index: Stacking order (higher = front) */
z-index: 10;
```

### 7. Flexbox vs Grid - When to use?

**Answer:**
```
Flexbox:
✅ One-dimensional (row OR column)
✅ Content-first (size based on content)
✅ Good for: Components, navigation, card layouts
✅ Simpler for basic layouts

Grid:
✅ Two-dimensional (rows AND columns)
✅ Layout-first (define structure first)
✅ Good for: Page layouts, complex grids
✅ More powerful for complex layouts

Often use both together!
Grid for overall layout, Flexbox for components
```

### 8. Responsive Design & Media Queries

**Answer:**
```css
/* Mobile-first approach */
.container {
  width: 100%;
  padding: 10px;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    width: 750px;
    padding: 20px;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    width: 1000px;
  }
}

/* Common breakpoints */
/* Mobile: < 576px */
/* Tablet: 576px - 768px */
/* Desktop: 768px - 1024px */
/* Large: > 1024px */

/* Responsive units */
em: Relative to parent font-size
rem: Relative to root font-size (prefer this)
%: Relative to parent
vw/vh: Viewport width/height
```

### 9. Pseudo-classes vs Pseudo-elements

**Answer:**
```css
/* Pseudo-classes (:) - Select elements in specific states */
a:hover { color: red; }
a:focus { outline: 2px solid blue; }
input:disabled { opacity: 0.5; }
li:first-child { font-weight: bold; }
li:nth-child(odd) { background: #f0f0f0; }

/* Pseudo-elements (::) - Style specific parts of elements */
p::first-letter { font-size: 2em; }
p::first-line { color: blue; }
.button::before { content: "→ "; }
.button::after { content: " ←"; }
::selection { background: yellow; }
input::placeholder { color: gray; }

Remember: One colon vs two colons
```

### 10. CSS Variables (Custom Properties)

**Answer:**
```css
/* Define variables */
:root {
  --primary-color: #3498db;
  --secondary-color: #2ecc71;
  --font-main: Arial, sans-serif;
  --spacing: 8px;
}

/* Use variables */
.button {
  background: var(--primary-color);
  font-family: var(--font-main);
  padding: calc(var(--spacing) * 2);
}

/* Override in specific scope */
.dark-mode {
  --primary-color: #5dade2;
}

Benefits:
✅ Reusability
✅ Easy theme switching
✅ Can be updated with JavaScript
✅ No preprocessor needed
```

---

## Quick Fire Questions

**Q: Difference between display: none and visibility: hidden?**
```css
display: none;
- Removes from layout
- No space taken
- Can't interact

visibility: hidden;
- Invisible but space remains
- Still in layout
- Can't interact

opacity: 0;
- Invisible but space remains
- Can still interact
```

**Q: What is the difference between padding and margin?**
```
Padding: Space inside border
Margin: Space outside border

Padding affects element size
Margin doesn't (unless box-sizing)
```

**Q: What is CSS specificity?**
```
Order of importance:
1. !important (avoid)
2. Inline styles
3. IDs
4. Classes, attributes, pseudo-classes
5. Elements, pseudo-elements

If equal specificity, last one wins
```

**Q: What are CSS preprocessors?**
```
Sass, LESS, Stylus

Features:
- Variables
- Nesting
- Mixins (reusable code blocks)
- Functions
- Imports

Compiles to regular CSS
```

**Q: What is BEM?**
```css
/* Block Element Modifier methodology */

/* Block */
.card { }

/* Element (child) */
.card__title { }
.card__button { }

/* Modifier (variation) */
.card--featured { }
.card__button--primary { }

Benefits: Clear naming, no specificity issues
```

---

**Next**: [Coding Challenges](./coding-challenges.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

