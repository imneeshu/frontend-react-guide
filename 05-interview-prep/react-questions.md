# React Interview Questions

> Ace your React interviews - comprehensive Q&A

[← Back to Roadmap](../learning-roadmap.md)

---

## 🔥 Most Important React Questions

### 1. What is React? Why use it?

**Answer:**
```
React is a JavaScript library for building user interfaces.

Why React?
✅ Component-based architecture (reusable)
✅ Virtual DOM (fast updates)
✅ One-way data flow (predictable)
✅ Large ecosystem and community
✅ Used by Facebook, Instagram, Netflix, Airbnb
✅ React Native for mobile apps
✅ Declarative (describe UI, React handles updates)

Created by: Facebook (Meta) in 2011, open-sourced 2013
```

---

### 2. What is Virtual DOM?

**Answer:**
```
Virtual DOM is a lightweight copy of the real DOM kept in memory.

How it works:
1. State changes → React creates new Virtual DOM
2. Compares with previous Virtual DOM (diffing)
3. Calculates minimum changes needed (reconciliation)
4. Updates only changed parts in real DOM (batching)

Why faster?
- DOM manipulation is slow
- Virtual DOM is just JavaScript objects
- Batch updates minimize reflows/repaints

Real DOM: Update entire tree
Virtual DOM: Update only what changed
```

---

### 3. What is JSX?

**Answer:**
```jsx
JSX (JavaScript XML) is syntax extension that looks like HTML.

// JSX
const element = <h1>Hello, {name}!</h1>;

// Compiles to:
const element = React.createElement(
  'h1',
  null,
  'Hello, ', name, '!'
);

Rules:
- Must return single parent element
- Close all tags
- Use className (not class)
- Use camelCase for attributes
- JavaScript in curly braces {}
```

---

### 4. Components - Function vs Class

**Answer:**
```jsx
// Function Component (Modern, use this)
function Welcome({ name }) {
  return <h1>Hello, {name}</h1>;
}

// Class Component (Legacy)
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

Differences:
Function:
✅ Simpler, less code
✅ Hooks for state/effects
✅ No 'this' keyword
✅ Better performance
✅ Recommended by React team

Class:
❌ More boilerplate
❌ Lifecycle methods
❌ 'this' binding issues
❌ Legacy pattern
```

---

### 5. Props vs State

**Answer:**
```jsx
// Props: Passed from parent (read-only)
function Child({ name, age }) {
  return <p>{name} is {age}</p>;
}

<Child name="John" age={30} />

// State: Internal to component (mutable)
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}

Key Differences:
Props:
- From parent
- Read-only
- External data
- Like function parameters

State:
- Internal
- Mutable (via setState)
- Triggers re-render
- Like local variables
```

---

### 6. What are React Hooks? Why were they introduced?

**Answer:**
```
Hooks are functions that let you use React features in function components.

Common Hooks:
- useState: Add state
- useEffect: Side effects
- useContext: Access context
- useRef: DOM refs, mutable values
- useMemo: Memoize values
- useCallback: Memoize functions
- useReducer: Complex state logic

Why introduced? (React 16.8, 2019)
Problems with classes:
❌ Confusing 'this' keyword
❌ Complex lifecycle methods
❌ Hard to reuse stateful logic
❌ Wrapper hell (HOCs, render props)

Hooks solve:
✅ State in function components
✅ Easier logic reuse (custom hooks)
✅ Simpler components
✅ No 'this' confusion
```

---

### 7. useState Hook

**Answer:**
```jsx
import { useState } from 'react';

function Counter() {
  // [stateValue, setterFunction] = useState(initialValue)
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}

// Functional update (when next state depends on previous)
setCount(prevCount => prevCount + 1);

// Multiple state variables
const [name, setName] = useState('');
const [age, setAge] = useState(0);

// State with object
const [user, setUser] = useState({ name: '', age: 0 });
setUser({ ...user, name: 'John' }); // Spread to merge

// Lazy initialization (expensive computation)
const [state, setState] = useState(() => {
  return expensiveComputation();
});
```

---

### 8. useEffect Hook

**Answer:**
```jsx
import { useEffect } from 'react';

// Runs after every render
useEffect(() => {
  console.log('Rendered');
});

// Runs only on mount (componentDidMount)
useEffect(() => {
  console.log('Mounted');
}, []); // Empty dependency array

// Runs when dependencies change
useEffect(() => {
  console.log('Count changed:', count);
}, [count]);

// Cleanup (componentWillUnmount)
useEffect(() => {
  const timer = setInterval(() => {
    console.log('Tick');
  }, 1000);
  
  return () => {
    clearInterval(timer); // Cleanup
  };
}, []);

Common use cases:
- Fetching data
- Subscriptions
- DOM manipulation
- Timers
- Logging
```

---

### 9. What is Lifting State Up?

**Answer:**
```jsx
// Shared state should live in closest common ancestor

function Parent() {
  const [temperature, setTemperature] = useState(0);
  
  return (
    <>
      <Input value={temperature} onChange={setTemperature} />
      <Display value={temperature} />
    </>
  );
}

// Both components can access/modify same state

Why?
- Share data between siblings
- Single source of truth
- Easier to debug
- More predictable

Data flows down (props), events flow up (callbacks)
```

---

### 10. Controlled vs Uncontrolled Components

**Answer:**
```jsx
// Controlled: React controls the value
function Controlled() {
  const [value, setValue] = useState('');
  
  return (
    <input 
      value={value}
      onChange={e => setValue(e.target.value)}
    />
  );
}

// Uncontrolled: DOM controls the value
function Uncontrolled() {
  const inputRef = useRef();
  
  const handleSubmit = () => {
    console.log(inputRef.current.value);
  };
  
  return <input ref={inputRef} />;
}

When to use?
Controlled (recommended): 
- Form validation
- Conditional rendering
- Enforcing input format
- Multiple components need value

Uncontrolled:
- Quick forms
- File inputs (always uncontrolled)
- Integration with non-React code
```

---

### 11. What is the key prop? Why is it important?

**Answer:**
```jsx
// Keys help React identify which items changed

{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

Why needed?
- Efficient list updates
- Preserves component state
- Prevents bugs

Rules:
✅ Must be unique among siblings
✅ Should be stable (same item = same key)
✅ Use unique ID from data

❌ Don't use array index (unless static list)
❌ Don't use Math.random() (changes every render)

// Bad
{items.map((item, index) => (
  <li key={index}>{item}</li>
))}

// Good
{items.map(item => (
  <li key={item.id}>{item}</li>
))}
```

---

### 12. What is React Context?

**Answer:**
```jsx
// Share data without passing props through every level

import { createContext, useContext } from 'react';

// Create context
const ThemeContext = createContext();

// Provider
function App() {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// Consumer
function Toolbar() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      {theme}
    </button>
  );
}

When to use?
✅ Global data (theme, auth, language)
✅ Avoid prop drilling
✅ Small to medium apps

Don't overuse:
❌ For all state (use local state first)
❌ Frequently updating data (performance issues)
```

---

### 13. useRef Hook

**Answer:**
```jsx
import { useRef } from 'react';

// 1. Access DOM elements
function TextInput() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus</button>
    </>
  );
}

// 2. Store mutable values (doesn't trigger re-render)
function Timer() {
  const intervalRef = useRef(null);
  
  const start = () => {
    intervalRef.current = setInterval(() => {
      console.log('Tick');
    }, 1000);
  };
  
  const stop = () => {
    clearInterval(intervalRef.current);
  };
  
  return (
    <>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}

useRef vs useState:
useRef: Doesn't trigger re-render, for DOM/mutable values
useState: Triggers re-render, for UI state
```

---

### 14. useMemo and useCallback

**Answer:**
```jsx
import { useMemo, useCallback } from 'react';

// useMemo: Memoize computed values
function ExpensiveComponent({ items, filter }) {
  const filteredItems = useMemo(() => {
    console.log('Filtering...');
    return items.filter(item => item.category === filter);
  }, [items, filter]); // Only recompute when these change
  
  return <ul>{filteredItems.map(...)}</ul>;
}

// useCallback: Memoize functions
function Parent() {
  const [count, setCount] = useState(0);
  
  // Function reference stays same unless count changes
  const handleClick = useCallback(() => {
    console.log(count);
  }, [count]);
  
  return <Child onClick={handleClick} />;
}

When to use?
useMemo:
- Expensive calculations
- Prevent unnecessary computations
- Optimize child re-renders

useCallback:
- Pass to optimized child components
- Dependency in useEffect
- Prevent function recreation

Don't overuse! Only when you have performance issues.
```

---

### 15. React Component Lifecycle

**Answer:**
```jsx
// In function components with Hooks:

function Component() {
  // 1. Mounting (component added to DOM)
  useEffect(() => {
    console.log('Mounted');
    // Fetch data, setup subscriptions
  }, []);
  
  // 2. Updating (when props/state change)
  useEffect(() => {
    console.log('Count updated:', count);
  }, [count]);
  
  // 3. Unmounting (component removed from DOM)
  useEffect(() => {
    return () => {
      console.log('Unmounted');
      // Cleanup: timers, subscriptions
    };
  }, []);
  
  return <div>{count}</div>;
}

Class component equivalent:
- componentDidMount
- componentDidUpdate
- componentWillUnmount
```

---

### 16. How to optimize React performance?

**Answer:**
```jsx
// 1. Use React.memo (prevent unnecessary re-renders)
const Child = React.memo(({ name }) => {
  return <div>{name}</div>;
});

// 2. useMemo for expensive calculations
const value = useMemo(() => expensiveCalc(a, b), [a, b]);

// 3. useCallback for functions
const handleClick = useCallback(() => {
  doSomething();
}, []);

// 4. Code splitting (lazy loading)
const LazyComponent = lazy(() => import('./Component'));

<Suspense fallback={<div>Loading...</div>}>
  <LazyComponent />
</Suspense>

// 5. Virtualization (for long lists)
// Use react-window or react-virtualized

// 6. Avoid inline functions/objects in JSX
// Bad
<Child onClick={() => {}} />
<Child style={{ color: 'red' }} />

// Good
const handleClick = () => {};
const style = { color: 'red' };
<Child onClick={handleClick} style={style} />

// 7. Use production build
// 8. Optimize images (lazy load, WebP format)
// 9. Debounce/throttle expensive operations
// 10. Use fragments to avoid extra DOM nodes
```

---

### 17. What is Redux? When to use it?

**Answer:**
```
Redux is a state management library.

Core Concepts:
- Store: Single source of truth (global state)
- Actions: Describe what happened
- Reducers: Specify how state changes

Flow:
Component → dispatch(action) → Reducer → Store → Component

When to use?
✅ Large app with complex state
✅ State shared by many components
✅ State updates frequently
✅ Need time-travel debugging
✅ Medium to large teams

Don't use if:
❌ Small app
❌ Mostly local component state
❌ Learning React (learn React first!)

Alternatives:
- Context API (built-in, simpler)
- Zustand (lightweight)
- Jotai (atomic state)
- MobX (reactive)
```

---

### 18. Error Boundaries

**Answer:**
```jsx
// Catch JavaScript errors in child components

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    console.log('Error:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>

Note: Must be class component (no hook equivalent yet)

Catches errors in:
✅ Rendering
✅ Lifecycle methods
✅ Constructors

Doesn't catch:
❌ Event handlers (use try/catch)
❌ Async code
❌ Server-side rendering
❌ Errors in error boundary itself
```

---

### 19. React Router

**Answer:**
```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<User />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

// Access params
import { useParams } from 'react-router-dom';

function User() {
  const { id } = useParams();
  return <div>User {id}</div>;
}

// Navigation
import { useNavigate } from 'react-router-dom';

const navigate = useNavigate();
navigate('/home');
navigate(-1); // Go back
```

---

### 20. Custom Hooks

**Answer:**
```jsx
// Reusable logic across components

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, [url]);
  
  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error!</div>;
  
  return <div>{user.name}</div>;
}

Rules:
✅ Must start with "use"
✅ Can call other hooks
✅ Follow hooks rules
```

---

## 🎯 Common Coding Challenges

### 1. Build a Counter Component

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### 2. Toggle Component

```jsx
function Toggle() {
  const [isOn, setIsOn] = useState(false);
  
  return (
    <button onClick={() => setIsOn(!isOn)}>
      {isOn ? 'ON' : 'OFF'}
    </button>
  );
}
```

### 3. Todo List

```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');
  
  const addTodo = () => {
    setTodos([...todos, { id: Date.now(), text: input }]);
    setInput('');
  };
  
  const removeTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };
  
  return (
    <div>
      <input 
        value={input}
        onChange={e => setInput(e.target.value)}
      />
      <button onClick={addTodo}>Add</button>
      
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            {todo.text}
            <button onClick={() => removeTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 4. Fetch and Display Data

```jsx
function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setLoading(false);
      });
  }, []);
  
  if (loading) return <div>Loading...</div>;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## 💡 Interview Tips

1. **Explain your approach** before coding
2. **Ask clarifying questions** (requirements, edge cases)
3. **Start simple**, then add features
4. **Think out loud** while coding
5. **Test your component** with examples
6. **Discuss trade-offs** (performance, maintainability)
7. **Know when NOT to use something** (Redux, useMemo, etc.)

---

## 📚 Study Plan

**Week 1-2:** Basics (components, props, state, hooks)
**Week 3:** Advanced hooks, performance
**Week 4:** Context, routing, patterns
**Week 5:** Practice coding challenges
**Week 6:** Mock interviews

---

**Next**: [HTML/CSS Questions](./html-css-questions.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

