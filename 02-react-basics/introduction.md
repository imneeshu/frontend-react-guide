# React Introduction & Setup

> Get started with React - the most popular frontend library

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [What is React?](#what-is-react)
2. [Why React?](#why-react)
3. [Setting Up React](#setting-up-react)
4. [Project Structure](#project-structure)
5. [Your First Component](#your-first-component)
6. [JSX Basics](#jsx-basics)
7. [Interview Questions](#interview-questions)

---

## What is React?

**React** is a JavaScript library for building user interfaces.

### Key Points
- **Library, not Framework**: React focuses on the view layer only
- **Component-Based**: Build encapsulated components that manage their own state
- **Declarative**: Describe what the UI should look like, React handles the updates
- **Learn Once, Write Anywhere**: React, React Native, React VR

### Who Created React?
- Created by **Facebook (Meta)** in 2011
- Open-sourced in 2013
- Used by Facebook, Instagram, Netflix, Airbnb, etc.

---

## Why React?

### Advantages

#### 1. Component Reusability
```jsx
// Create once, use everywhere
<Button text="Click me" />
<Button text="Submit" color="blue" />
<Button text="Cancel" variant="outlined" />
```

#### 2. Virtual DOM (Fast)
```
Real DOM: Slow, entire tree re-renders
Virtual DOM: Fast, only changed parts update
```

#### 3. Large Ecosystem
- Huge community
- Tons of libraries and tools
- Excellent documentation
- Job opportunities

#### 4. One-Way Data Flow
```
Parent → Child (predictable, easier to debug)
```

#### 5. React Developer Tools
Browser extension for debugging React apps

---

## Setting Up React

### Method 1: Create React App (CRA) - Beginner Friendly

```bash
# Create new app
npx create-react-app my-app

# Navigate to project
cd my-app

# Start development server
npm start
```

**Pros**: Zero configuration, perfect for learning  
**Cons**: Heavy, slower builds

### Method 2: Vite (Recommended for Production)

```bash
# Create new app with Vite
npm create vite@latest my-app -- --template react

# Or with TypeScript
npm create vite@latest my-app -- --template react-ts

# Navigate and install
cd my-app
npm install

# Start dev server
npm run dev
```

**Pros**: Fast, lightweight, modern  
**Cons**: Manual configuration for some features

### Method 3: Next.js (For Full Applications)

```bash
# Create Next.js app
npx create-next-app@latest my-app

cd my-app
npm run dev
```

**Pros**: Server-side rendering, routing included  
**Cons**: More complex, learning curve

### Comparison

| Feature | CRA | Vite | Next.js |
|---------|-----|------|---------|
| **Speed** | Slow | ⚡ Fast | Medium |
| **Setup** | Easy | Easy | Medium |
| **Best For** | Learning | Modern SPAs | Full Apps |
| **SSR** | ❌ | ❌ | ✅ |
| **Routing** | Manual | Manual | Built-in |

**For this guide**: Use **Vite**

---

## Project Structure

### Vite React Project

```
my-app/
├── node_modules/       # Dependencies
├── public/             # Static files
│   └── vite.svg
├── src/                # Source code
│   ├── assets/         # Images, fonts, etc.
│   ├── App.css         # App styles
│   ├── App.jsx         # Main App component
│   ├── index.css       # Global styles
│   └── main.jsx        # Entry point
├── .gitignore
├── index.html          # HTML template
├── package.json        # Dependencies & scripts
└── vite.config.js      # Vite configuration
```

### Key Files

#### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My React App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

#### `src/main.jsx` (Entry Point)
```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

#### `src/App.jsx` (Main Component)
```jsx
import './App.css'

function App() {
  return (
    <div className="App">
      <h1>Hello React!</h1>
    </div>
  )
}

export default App
```

---

## Your First Component

### Create a Component

#### `src/components/Welcome.jsx`
```jsx
function Welcome() {
  return (
    <div>
      <h1>Welcome to React!</h1>
      <p>Let's build something amazing.</p>
    </div>
  )
}

export default Welcome
```

### Use the Component

#### `src/App.jsx`
```jsx
import Welcome from './components/Welcome'

function App() {
  return (
    <div className="App">
      <Welcome />
    </div>
  )
}

export default App
```

### Component Naming Rules

✅ **Correct:**
```jsx
// PascalCase
function Welcome() { }
function UserProfile() { }
function NavBar() { }
```

❌ **Incorrect:**
```jsx
// lowercase (treated as HTML elements)
function welcome() { }  // ❌
function userprofile() { }  // ❌
```

---

## JSX Basics

### What is JSX?

**JSX (JavaScript XML)** is syntax extension that looks like HTML but is JavaScript.

```jsx
// JSX
const element = <h1>Hello World!</h1>;

// Compiles to JavaScript
const element = React.createElement('h1', null, 'Hello World!');
```

### JSX Rules

#### 1. Return Single Parent Element

```jsx
// ❌ Wrong - Multiple root elements
function Component() {
  return (
    <h1>Title</h1>
    <p>Paragraph</p>
  )
}

// ✅ Correct - Wrapped in div
function Component() {
  return (
    <div>
      <h1>Title</h1>
      <p>Paragraph</p>
    </div>
  )
}

// ✅ Better - Use Fragment (no extra DOM node)
function Component() {
  return (
    <>
      <h1>Title</h1>
      <p>Paragraph</p>
    </>
  )
}
```

#### 2. Close All Tags

```jsx
// ❌ Wrong
<img src="image.jpg">
<input type="text">

// ✅ Correct
<img src="image.jpg" />
<input type="text" />
```

#### 3. Use className Instead of class

```jsx
// ❌ Wrong
<div class="container">

// ✅ Correct
<div className="container">
```

#### 4. Use camelCase for Attributes

```jsx
// HTML attributes in JSX use camelCase
<button onClick={handleClick}>Click</button>
<label htmlFor="name">Name:</label>
<div tabIndex={0}>Content</div>
```

### JavaScript in JSX

Use curly braces `{}` for JavaScript expressions:

```jsx
function Greeting() {
  const name = 'John';
  const age = 30;
  
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old.</p>
      <p>Next year: {age + 1}</p>
      <p>{age >= 18 ? 'Adult' : 'Minor'}</p>
    </div>
  )
}
```

### Inline Styles

```jsx
function StyledComponent() {
  const styles = {
    color: 'blue',
    fontSize: '20px',
    backgroundColor: '#f0f0f0'
  };
  
  return (
    <div style={styles}>
      <p style={{ color: 'red', fontWeight: 'bold' }}>
        Inline styled text
      </p>
    </div>
  )
}
```

### Comments in JSX

```jsx
function Component() {
  return (
    <div>
      {/* This is a comment */}
      <h1>Title</h1>
      
      {/* 
        Multi-line
        comment
      */}
      <p>Paragraph</p>
    </div>
  )
}
```

### Conditional Rendering

```jsx
function UserGreeting({ isLoggedIn, username }) {
  return (
    <div>
      {/* Using ternary */}
      {isLoggedIn ? (
        <h1>Welcome back, {username}!</h1>
      ) : (
        <h1>Please log in</h1>
      )}
      
      {/* Using && */}
      {isLoggedIn && <p>You have new messages</p>}
    </div>
  )
}
```

### Lists in JSX

```jsx
function TodoList() {
  const todos = ['Learn React', 'Build project', 'Get job'];
  
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>{todo}</li>
      ))}
    </ul>
  )
}

// Better: Use unique id as key
function TodoList() {
  const todos = [
    { id: 1, text: 'Learn React' },
    { id: 2, text: 'Build project' },
    { id: 3, text: 'Get job' }
  ];
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  )
}
```

---

## Interview Questions

**Q1: What is React?**
```
React is a JavaScript library for building user interfaces,
created by Facebook. It's component-based, declarative, and
uses a virtual DOM for efficient updates.
```

**Q2: What is JSX?**
```
JSX (JavaScript XML) is a syntax extension for JavaScript
that looks like HTML. It makes it easier to write React
components.

const element = <h1>Hello</h1>;

It compiles to:
React.createElement('h1', null, 'Hello')
```

**Q3: What is the Virtual DOM?**
```
The Virtual DOM is a lightweight copy of the actual DOM.
React uses it to:
1. Keep UI in memory
2. Calculate differences (diffing)
3. Update only changed parts in real DOM

This makes updates faster and more efficient.
```

**Q4: What are components in React?**
```
Components are reusable, independent pieces of UI.
They're like JavaScript functions that return HTML (JSX).

Two types:
1. Function components (modern)
2. Class components (older)

function Welcome() {
  return <h1>Hello</h1>;
}
```

**Q5: Function vs Class Components?**
```jsx
// Function Component (Modern, Preferred)
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// Class Component (Older)
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

Use function components with hooks.
```

**Q6: What is React.StrictMode?**
```jsx
<React.StrictMode>
  <App />
</React.StrictMode>

Benefits:
- Detects potential problems
- Warns about deprecated methods
- Helps write better code
- Only runs in development
```

**Q7: What is the difference between React and ReactDOM?**
```
React: Core library for creating components
ReactDOM: Connects React to the browser DOM

import React from 'react';
import ReactDOM from 'react-dom/client';

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```

**Q8: Why can't we return multiple elements?**
```jsx
// ❌ Error
function Component() {
  return (
    <h1>Title</h1>
    <p>Text</p>
  )
}

// ✅ Must have single parent
function Component() {
  return (
    <>
      <h1>Title</h1>
      <p>Text</p>
    </>
  )
}

Reason: JSX transpiles to React.createElement(),
which can only return one element.
```

**Q9: What are Fragments?**
```jsx
// Old way - extra div in DOM
<div>
  <h1>Title</h1>
  <p>Text</p>
</div>

// Fragment - no extra DOM node
<React.Fragment>
  <h1>Title</h1>
  <p>Text</p>
</React.Fragment>

// Short syntax
<>
  <h1>Title</h1>
  <p>Text</p>
</>
```

**Q10: What is the key prop?**
```jsx
// Helps React identify which items changed
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

Rules:
- Must be unique among siblings
- Should be stable (same item = same key)
- Don't use array index as key (unless static list)

Why needed: Efficient list updates
```

---

## Practice Exercises

### Exercise 1: Hello World
1. Create a new Vite React project
2. Create a component that displays your name
3. Style it with CSS

### Exercise 2: Profile Card
Create a component that displays:
- Profile picture
- Name
- Bio
- Social links

### Exercise 3: Product List
Display a list of products with:
- Image
- Name
- Price
- Description

### Exercise 4: Navigation Bar
Build a navbar with:
- Logo
- Menu items
- Search bar

---

## Common Errors & Solutions

### Error 1: Adjacent JSX elements
```
Adjacent JSX elements must be wrapped in an enclosing tag
```
**Solution**: Wrap in Fragment `<>...</>`

### Error 2: class is not a valid prop
```
Warning: Invalid DOM property `class`
```
**Solution**: Use `className` instead

### Error 3: Each child should have unique key
```
Warning: Each child in a list should have a unique "key" prop
```
**Solution**: Add `key` prop to list items

---

## Resources

- [React Official Docs](https://react.dev/)
- [React Tutorial](https://react.dev/learn)
- [Vite Documentation](https://vitejs.dev/)
- [React Dev Tools](https://react.dev/learn/react-developer-tools)

---

**Next Step**: [Components & JSX](./components.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

