# CSS - Basics to Advanced

> Style your web pages beautifully

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [What is CSS?](#what-is-css)
2. [CSS Basics](#basics)
3. [Selectors](#selectors)
4. [Box Model](#box-model)
5. [Flexbox](#flexbox)
6. [Grid](#grid)
7. [Responsive Design](#responsive-design)
8. [Animations](#animations)
9. [Best Practices](#best-practices)
10. [Interview Questions](#interview-questions)

---

## What is CSS?

**CSS (Cascading Style Sheets)** controls the presentation of HTML elements.

- **Styling**: Colors, fonts, layouts
- **Responsive**: Adapt to different screen sizes
- **Animations**: Add motion and transitions

---

## Basics

### Three Ways to Add CSS

#### 1. Inline CSS (Not Recommended)
```html
<p style="color: blue; font-size: 16px;">Text</p>
```

#### 2. Internal CSS
```html
<head>
    <style>
        p {
            color: blue;
            font-size: 16px;
        }
    </style>
</head>
```

#### 3. External CSS (Best Practice)
```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* styles.css */
p {
    color: blue;
    font-size: 16px;
}
```

### Basic Syntax

```css
selector {
    property: value;
    another-property: value;
}
```

### Common Properties

```css
/* Text */
color: #333333;
font-size: 16px;
font-family: Arial, sans-serif;
font-weight: bold;
text-align: center;
text-decoration: underline;
line-height: 1.5;

/* Background */
background-color: #f0f0f0;
background-image: url('image.jpg');
background-size: cover;
background-position: center;

/* Spacing */
margin: 10px;
padding: 20px;
margin-top: 10px;
padding-left: 15px;

/* Border */
border: 1px solid #ddd;
border-radius: 8px;
border-bottom: 2px solid blue;

/* Display */
display: block;
display: inline;
display: none;
visibility: hidden;

/* Size */
width: 100px;
height: 50px;
max-width: 1200px;
min-height: 300px;
```

---

## Selectors

### Basic Selectors

```css
/* Element Selector */
p {
    color: black;
}

/* Class Selector */
.button {
    background: blue;
}

/* ID Selector */
#header {
    font-size: 24px;
}

/* Universal Selector */
* {
    margin: 0;
    padding: 0;
}
```

### Combinators

```css
/* Descendant Selector (all p inside div) */
div p {
    color: red;
}

/* Child Selector (direct children only) */
div > p {
    color: blue;
}

/* Adjacent Sibling (immediately after) */
h1 + p {
    font-weight: bold;
}

/* General Sibling (all siblings after) */
h1 ~ p {
    color: gray;
}
```

### Attribute Selectors

```css
/* Has attribute */
input[type] {
    border: 1px solid gray;
}

/* Specific value */
input[type="text"] {
    background: white;
}

/* Starts with */
a[href^="https"] {
    color: green;
}

/* Ends with */
img[src$=".jpg"] {
    border: 2px solid black;
}

/* Contains */
a[href*="google"] {
    color: red;
}
```

### Pseudo-classes

```css
/* Link states */
a:link { color: blue; }
a:visited { color: purple; }
a:hover { color: red; }
a:active { color: orange; }

/* Form states */
input:focus {
    border-color: blue;
}

input:disabled {
    background: gray;
}

input:checked + label {
    font-weight: bold;
}

/* Structural */
li:first-child { font-weight: bold; }
li:last-child { margin-bottom: 0; }
li:nth-child(2) { color: red; }
li:nth-child(odd) { background: #f0f0f0; }
li:nth-child(even) { background: white; }

/* Other */
div:not(.special) { opacity: 0.5; }
p:empty { display: none; }
```

### Pseudo-elements

```css
/* Before and After */
.button::before {
    content: "→ ";
}

.button::after {
    content: " ←";
}

/* First letter/line */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
}

p::first-line {
    color: blue;
}

/* Selection */
::selection {
    background: yellow;
    color: black;
}

/* Placeholder */
input::placeholder {
    color: gray;
    opacity: 0.7;
}
```

---

## Box Model

Every element is a box with:

```
┌─────────────────────────────────┐
│         Margin (transparent)     │
│  ┌───────────────────────────┐  │
│  │    Border                 │  │
│  │  ┌─────────────────────┐  │  │
│  │  │   Padding           │  │  │
│  │  │  ┌───────────────┐  │  │  │
│  │  │  │   Content     │  │  │  │
│  │  │  └───────────────┘  │  │  │
│  │  └─────────────────────┘  │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

```css
.box {
    /* Content area */
    width: 200px;
    height: 100px;
    
    /* Padding (inside border) */
    padding: 20px;
    /* padding: top right bottom left; */
    padding: 10px 20px 10px 20px;
    
    /* Border */
    border: 2px solid black;
    
    /* Margin (outside border) */
    margin: 10px;
    /* margin: top right bottom left; */
    margin: 10px 20px 10px 20px;
}

/* Box-sizing */
.box {
    box-sizing: border-box; /* width includes padding & border */
}

/* Common reset */
* {
    box-sizing: border-box;
}
```

---

## Flexbox

Perfect for one-dimensional layouts (row OR column).

### Container Properties

```css
.container {
    display: flex;
    
    /* Direction */
    flex-direction: row; /* default */
    flex-direction: column;
    flex-direction: row-reverse;
    flex-direction: column-reverse;
    
    /* Wrapping */
    flex-wrap: nowrap; /* default */
    flex-wrap: wrap;
    
    /* Main axis alignment */
    justify-content: flex-start; /* default */
    justify-content: center;
    justify-content: space-between;
    justify-content: space-around;
    justify-content: space-evenly;
    
    /* Cross axis alignment */
    align-items: stretch; /* default */
    align-items: center;
    align-items: flex-start;
    align-items: flex-end;
    
    /* Multiple lines */
    align-content: center;
    
    /* Gap between items */
    gap: 20px;
    column-gap: 20px;
    row-gap: 10px;
}
```

### Item Properties

```css
.item {
    /* Growth */
    flex-grow: 1; /* Take available space */
    
    /* Shrink */
    flex-shrink: 1; /* Shrink if needed */
    
    /* Base size */
    flex-basis: 200px;
    
    /* Shorthand */
    flex: 1; /* grow shrink basis */
    flex: 1 1 auto;
    
    /* Individual alignment */
    align-self: center;
    
    /* Order */
    order: 2;
}
```

### Common Flexbox Patterns

```css
/* Center content */
.center {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Navigation bar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

/* Card grid */
.grid {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.grid > .card {
    flex: 1 1 300px; /* Min 300px, grow to fill */
}
```

---

## Grid

Perfect for two-dimensional layouts (rows AND columns).

### Container Properties

```css
.container {
    display: grid;
    
    /* Columns */
    grid-template-columns: 200px 200px 200px;
    grid-template-columns: 1fr 1fr 1fr; /* Equal fractions */
    grid-template-columns: repeat(3, 1fr);
    grid-template-columns: 200px 1fr 200px;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    
    /* Rows */
    grid-template-rows: 100px auto 100px;
    
    /* Gap */
    gap: 20px;
    column-gap: 20px;
    row-gap: 10px;
    
    /* Alignment */
    justify-items: center; /* Horizontal */
    align-items: center; /* Vertical */
    justify-content: center; /* Grid horizontal */
    align-content: center; /* Grid vertical */
}
```

### Item Properties

```css
.item {
    /* Column placement */
    grid-column: 1 / 3; /* Start at 1, end before 3 */
    grid-column: span 2; /* Span 2 columns */
    grid-column-start: 1;
    grid-column-end: 3;
    
    /* Row placement */
    grid-row: 1 / 3;
    grid-row: span 2;
    
    /* Shorthand */
    grid-area: 1 / 1 / 3 / 3; /* row-start / col-start / row-end / col-end */
    
    /* Individual alignment */
    justify-self: center;
    align-self: center;
}
```

### Grid Template Areas

```css
.container {
    display: grid;
    grid-template-areas:
        "header header header"
        "sidebar main main"
        "footer footer footer";
    grid-template-columns: 200px 1fr 1fr;
    grid-template-rows: auto 1fr auto;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### Responsive Grid

```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

---

## Responsive Design

### Media Queries

```css
/* Mobile First Approach */
.container {
    width: 100%;
}

/* Tablets */
@media (min-width: 768px) {
    .container {
        width: 750px;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        width: 1000px;
    }
}

/* Large Desktop */
@media (min-width: 1440px) {
    .container {
        width: 1200px;
    }
}
```

### Common Breakpoints

```css
/* Extra small devices (phones) */
@media (max-width: 575px) { }

/* Small devices (tablets) */
@media (min-width: 576px) { }

/* Medium devices (tablets/small laptops) */
@media (min-width: 768px) { }

/* Large devices (desktops) */
@media (min-width: 992px) { }

/* Extra large devices (large desktops) */
@media (min-width: 1200px) { }
```

### Responsive Units

```css
/* Relative units */
em /* Relative to parent font-size */
rem /* Relative to root font-size */
% /* Relative to parent */
vw /* 1% of viewport width */
vh /* 1% of viewport height */
vmin /* 1% of smaller viewport dimension */
vmax /* 1% of larger viewport dimension */

/* Example */
.container {
    width: 90vw; /* 90% of viewport width */
    max-width: 1200px;
    margin: 0 auto;
}

.heading {
    font-size: 2rem; /* 32px if root is 16px */
}
```

---

## Animations

### Transitions

```css
.button {
    background: blue;
    color: white;
    padding: 10px 20px;
    transition: all 0.3s ease;
    /* transition: property duration timing-function delay; */
}

.button:hover {
    background: darkblue;
    transform: scale(1.1);
}

/* Specific properties */
.box {
    transition-property: background-color, transform;
    transition-duration: 0.3s, 0.5s;
    transition-timing-function: ease, ease-in-out;
    transition-delay: 0s, 0.1s;
}
```

### Transforms

```css
/* 2D Transforms */
.element {
    transform: translateX(50px);
    transform: translateY(20px);
    transform: translate(50px, 20px);
    transform: scale(1.5);
    transform: scale(1.2, 0.8);
    transform: rotate(45deg);
    transform: skew(10deg, 5deg);
    
    /* Multiple transforms */
    transform: translate(50px, 20px) rotate(45deg) scale(1.2);
}

/* 3D Transforms */
.element {
    transform: rotateX(45deg);
    transform: rotateY(45deg);
    transform: rotateZ(45deg);
    transform: translateZ(50px);
    transform-style: preserve-3d;
    perspective: 1000px;
}
```

### Keyframe Animations

```css
@keyframes slide-in {
    0% {
        transform: translateX(-100%);
        opacity: 0;
    }
    100% {
        transform: translateX(0);
        opacity: 1;
    }
}

.element {
    animation: slide-in 0.5s ease-out;
    /* animation: name duration timing-function delay iteration-count direction; */
}

/* Full syntax */
.element {
    animation-name: slide-in;
    animation-duration: 1s;
    animation-timing-function: ease-in-out;
    animation-delay: 0.5s;
    animation-iteration-count: infinite;
    animation-direction: alternate;
    animation-fill-mode: forwards;
}

/* Common animations */
@keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-20px); }
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}
```

---

## Best Practices

### 1. Use Meaningful Class Names

```css
/* ❌ Bad */
.btn1 { }
.red { }
.mb-10 { }

/* ✅ Good */
.button-primary { }
.error-message { }
.card-margin-bottom { }
```

### 2. Follow BEM Naming Convention

```css
/* Block__Element--Modifier */
.card { }
.card__title { }
.card__button { }
.card__button--primary { }
.card--featured { }
```

### 3. Organize Your CSS

```css
/* 1. Reset/Normalize */
* { box-sizing: border-box; }

/* 2. Variables */
:root {
    --primary-color: #3498db;
    --font-main: Arial, sans-serif;
}

/* 3. Base styles */
body { font-family: var(--font-main); }

/* 4. Layout */
.container { }
.header { }

/* 5. Components */
.button { }
.card { }

/* 6. Utilities */
.text-center { text-align: center; }
```

### 4. Use CSS Variables

```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --text-color: #333;
    --spacing-unit: 8px;
}

.button {
    background: var(--primary-color);
    padding: calc(var(--spacing-unit) * 2);
    color: var(--text-color);
}

/* Dark mode */
[data-theme="dark"] {
    --primary-color: #5dade2;
    --text-color: #ecf0f1;
}
```

### 5. Mobile-First Approach

```css
/* Base styles for mobile */
.container {
    padding: 10px;
}

/* Add complexity for larger screens */
@media (min-width: 768px) {
    .container {
        padding: 20px;
    }
}
```

### 6. Avoid !important

```css
/* ❌ Bad */
.button {
    color: red !important;
}

/* ✅ Good - Use specificity */
.card .button {
    color: red;
}
```

---

## Interview Questions

### Basic Questions

**Q1: What is CSS? What are its advantages?**
```
CSS (Cascading Style Sheets) controls the presentation of HTML.

Advantages:
- Separation of content and style
- Reusability across multiple pages
- Faster page loading (cached stylesheets)
- Easy maintenance
- Multiple device compatibility
```

**Q2: What are the different ways to include CSS?**
```
1. Inline: <p style="color: blue;">
2. Internal: <style> tag in <head>
3. External: <link rel="stylesheet" href="style.css"> (Best practice)
```

**Q3: Explain the CSS Box Model**
```
Every element is a box with:
- Content: The actual content
- Padding: Space inside the border
- Border: Border around padding
- Margin: Space outside the border

box-sizing: border-box makes width include padding and border
```

**Q4: What is the difference between class and ID selectors?**
```
ID (#id):
- Unique (use once per page)
- Higher specificity
- Used for JavaScript targeting

Class (.class):
- Reusable
- Lower specificity
- Used for styling multiple elements
```

**Q5: Explain specificity in CSS**
```
Order of specificity (highest to lowest):
1. !important (avoid using)
2. Inline styles (1,0,0,0)
3. IDs (#id) (0,1,0,0)
4. Classes, attributes, pseudo-classes (.class, [type], :hover) (0,0,1,0)
5. Elements, pseudo-elements (div, ::before) (0,0,0,1)

Example:
#nav .list li { } has specificity 0,1,1,1
.list li { } has specificity 0,0,1,1
```

**Q6: What is Flexbox? When would you use it?**
```
Flexbox is a one-dimensional layout method for arranging items 
in rows or columns.

Use Flexbox for:
- Navigation bars
- Card layouts
- Centering content
- Equal-height columns
- Any linear layout

display: flex;
justify-content: center;
align-items: center;
```

**Q7: What is CSS Grid? Flexbox vs Grid?**
```
Grid is a two-dimensional layout system.

Flexbox:
- One-dimensional (row OR column)
- Content-first (size based on content)
- Good for components

Grid:
- Two-dimensional (rows AND columns)
- Layout-first (define layout structure)
- Good for page layouts

Often use both together!
```

**Q8: What are pseudo-classes and pseudo-elements?**
```
Pseudo-classes (:): Select elements in specific states
- :hover, :focus, :nth-child(), :first-child

Pseudo-elements (::): Style specific parts of elements
- ::before, ::after, ::first-letter, ::selection

Example:
a:hover { color: red; } /* State */
p::first-letter { font-size: 2em; } /* Part of element */
```

**Q9: What is the difference between display: none and visibility: hidden?**
```
display: none:
- Removes element from layout
- No space occupied
- Cannot interact with element

visibility: hidden:
- Element invisible but space remains
- Still in layout
- Cannot interact with element

opacity: 0:
- Element invisible
- Space remains
- Can still interact with element
```

**Q10: What are CSS variables (custom properties)?**
```css
Define:
:root {
    --primary-color: #3498db;
    --spacing: 8px;
}

Use:
.button {
    background: var(--primary-color);
    padding: var(--spacing);
}

Benefits:
- Reusability
- Easy theme switching
- Can be updated with JavaScript
```

### Advanced Questions

**Q11: Explain positioning in CSS**
```css
static: Default, normal flow
relative: Positioned relative to normal position
absolute: Positioned relative to nearest positioned ancestor
fixed: Positioned relative to viewport (stays on scroll)
sticky: Switches between relative and fixed

.element {
    position: relative;
    top: 10px;
    left: 20px;
    z-index: 10;
}
```

**Q12: What are media queries? Write a mobile-first example**
```css
Mobile-first (start with mobile, add complexity):
.container {
    width: 100%;
    padding: 10px;
}

@media (min-width: 768px) {
    .container {
        width: 750px;
        padding: 20px;
    }
}

@media (min-width: 1024px) {
    .container {
        width: 1000px;
    }
}
```

**Q13: How do you create a responsive grid without media queries?**
```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

auto-fit: Fits columns in available space
minmax(250px, 1fr): Min 250px, max 1 fraction
```

**Q14: What is the difference between em and rem?**
```
em: Relative to parent element's font-size
- 2em = 2 × parent font-size
- Can compound (nested elements)

rem: Relative to root element's font-size
- 2rem = 2 × root font-size (usually 16px)
- No compounding

Recommendation: Use rem for consistency
```

**Q15: How would you optimize CSS performance?**
```
1. Minimize CSS file size (minify, remove unused)
2. Reduce specificity complexity
3. Avoid deep nesting
4. Use efficient selectors (avoid universal *)
5. Load critical CSS inline
6. Defer non-critical CSS
7. Use CSS containment (contain property)
8. Avoid @import (use <link> instead)
9. Reduce repaints/reflows
10. Use will-change for animations
```

**Q16: Explain CSS preprocessors (Sass, LESS)**
```
Preprocessors extend CSS with:
- Variables
- Nesting
- Mixins (reusable code blocks)
- Functions
- Imports

Example (Sass):
$primary: #3498db;

.button {
    background: $primary;
    &:hover {
        background: darken($primary, 10%);
    }
}

Benefits: DRY code, maintainability, organization
```

**Q17: What is Critical CSS?**
```
CSS needed for above-the-fold content.

Benefits:
- Faster perceived load time
- Better First Contentful Paint (FCP)

Implementation:
1. Inline critical CSS in <head>
2. Load rest of CSS asynchronously
3. Use tools: Critical, Penthouse
```

**Q18: Explain CSS architecture methodologies**
```
BEM (Block Element Modifier):
.block__element--modifier

SMACSS (Scalable and Modular Architecture):
- Base, Layout, Module, State, Theme

OOCSS (Object-Oriented CSS):
- Separate structure from skin
- Separate container from content

Atomic CSS:
.m-10 { margin: 10px; }
.text-center { text-align: center; }
```

---

## Practice Exercises

### Exercise 1: Create a Card Component
Build a responsive card with image, title, description, and button.

### Exercise 2: Navigation Bar
Create a responsive navbar that:
- Shows menu icon on mobile
- Shows full menu on desktop
- Highlights active page

### Exercise 3: Photo Gallery
Build a responsive grid gallery using CSS Grid.

### Exercise 4: Landing Page
Create a full landing page with:
- Hero section
- Features section (3 columns)
- Testimonials
- Contact form
- Footer

---

## Resources

- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [CSS Tricks](https://css-tricks.com/)
- [Flexbox Froggy](https://flexboxfroggy.com/) - Learn Flexbox game
- [Grid Garden](https://cssgridgarden.com/) - Learn Grid game
- [Can I Use](https://caniuse.com/) - Browser compatibility

---

**Next Step**: [JavaScript Fundamentals](./javascript.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

