# React Hooks

> Master the essential React Hooks

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [useState](#usestate)
2. [useEffect](#useeffect)
3. [useRef](#useref)
4. [useContext](#usecontext)
5. [useMemo](#usememo)
6. [useCallback](#usecallback)
7. [useReducer](#usereducer)
8. [Custom Hooks](#custom-hooks)
9. [Rules of Hooks](#rules-of-hooks)
10. [Interview Questions](#interview-questions)

---

## useState

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

// Functional update
function Counter() {
  const [count, setCount] = useState(0);
  
  const increment = () => {
    setCount(prev => prev + 1);
  };
  
  return <button onClick={increment}>Count: {count}</button>;
}

// Lazy initialization (expensive computation)
const [state, setState] = useState(() => {
  const initialState = expensiveComputation();
  return initialState;
});
```

---

## useEffect

### Basic Usage

```jsx
import { useEffect } from 'react';

function Component() {
  useEffect(() => {
    // Runs after every render
    console.log('Component rendered');
  });
  
  return <div>Hello</div>;
}
```

### With Dependencies

```jsx
function Component() {
  const [count, setCount] = useState(0);
  
  // Runs only when count changes
  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);
  
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### Run Once (componentDidMount)

```jsx
function Component() {
  useEffect(() => {
    // Runs once on mount
    console.log('Component mounted');
  }, []); // Empty dependency array
  
  return <div>Hello</div>;
}
```

### Cleanup (componentWillUnmount)

```jsx
function Timer() {
  useEffect(() => {
    const interval = setInterval(() => {
      console.log('Tick');
    }, 1000);
    
    // Cleanup function
    return () => {
      clearInterval(interval);
      console.log('Timer cleaned up');
    };
  }, []);
  
  return <div>Timer running...</div>;
}
```

### Fetching Data

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    setLoading(true);
    
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, [userId]); // Re-fetch when userId changes
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return <div>{user.name}</div>;
}
```

---

## useRef

### Accessing DOM Elements

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <div>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

### Storing Mutable Values

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  const intervalRef = useRef(null);
  
  const start = () => {
    if (intervalRef.current) return;
    
    intervalRef.current = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);
  };
  
  const stop = () => {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  };
  
  useEffect(() => {
    return () => clearInterval(intervalRef.current);
  }, []);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

---

## useContext

### Creating and Using Context

```jsx
import { createContext, useContext, useState } from 'react';

// Create context
const ThemeContext = createContext();

// Provider component
function App() {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// Consumer component
function Toolbar() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <div style={{ background: theme === 'light' ? '#fff' : '#333' }}>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </button>
    </div>
  );
}
```

---

## useMemo

### Expensive Calculations

```jsx
import { useMemo } from 'react';

function ProductList({ products, filter }) {
  // Only recalculates when products or filter changes
  const filteredProducts = useMemo(() => {
    console.log('Filtering products...');
    return products.filter(p => p.category === filter);
  }, [products, filter]);
  
  return (
    <ul>
      {filteredProducts.map(p => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

---

## useCallback

### Memoizing Functions

```jsx
import { useCallback } from 'react';

function TodoList() {
  const [todos, setTodos] = useState([]);
  
  // Function reference stays the same unless todos changes
  const addTodo = useCallback((text) => {
    setTodos(prev => [...prev, { id: Date.now(), text }]);
  }, []);
  
  const removeTodo = useCallback((id) => {
    setTodos(prev => prev.filter(t => t.id !== id));
  }, []);
  
  return (
    <div>
      <AddTodoForm onAdd={addTodo} />
      <TodoItems todos={todos} onRemove={removeTodo} />
    </div>
  );
}
```

---

## useReducer

### Complex State Logic

```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return initialState;
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  
  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

---

## Custom Hooks

### useFetch Hook

```jsx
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
```

### useLocalStorage Hook

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}

// Usage
function App() {
  const [name, setName] = useLocalStorage('name', '');
  
  return (
    <input 
      value={name}
      onChange={e => setName(e.target.value)}
    />
  );
}
```

---

## Rules of Hooks

### ✅ Do's

```jsx
function Component() {
  // ✅ Call at top level
  const [state, setState] = useState(0);
  const [another, setAnother] = useState('');
  
  // ✅ Call in custom hooks
  const data = useCustomHook();
  
  return <div>{state}</div>;
}
```

### ❌ Don'ts

```jsx
function Component() {
  // ❌ Don't call in conditions
  if (condition) {
    const [state, setState] = useState(0);
  }
  
  // ❌ Don't call in loops
  for (let i = 0; i < 5; i++) {
    useEffect(() => {});
  }
  
  // ❌ Don't call in nested functions
  function handleClick() {
    const [state, setState] = useState(0);
  }
}
```

---

## Interview Questions

**Q1: What are Hooks?**
```
Functions that let you use React features in function components.
- useState: Add state
- useEffect: Perform side effects
- useContext: Access context
- etc.

Introduced in React 16.8 (2019)
```

**Q2: Why were Hooks introduced?**
```
Problems with class components:
1. Complex lifecycle methods
2. 'this' keyword confusion
3. Hard to reuse stateful logic
4. Wrapper hell (HOCs, render props)

Hooks solve these by allowing:
- State in function components
- Easier code reuse
- Simpler components
```

**Q3: What are the rules of Hooks?**
```
1. Only call at the top level (not in loops/conditions)
2. Only call from React functions (components/custom hooks)

Reason: React relies on hook call order to track state
```

**Q4: useState vs useRef?**
```
useState:
- Triggers re-render when updated
- For UI state

useRef:
- Doesn't trigger re-render
- For DOM refs, storing mutable values
- Persists across renders
```

**Q5: When to use useEffect?**
```
For side effects:
- Fetching data
- Subscriptions
- DOM manipulation
- Timers
- Logging

useEffect(() => {
  // Effect
  return () => {
    // Cleanup
  };
}, [dependencies]);
```

**Q6: useEffect cleanup?**
```jsx
useEffect(() => {
  const subscription = subscribe();
  
  // Cleanup runs:
  // 1. Before next effect
  // 2. On unmount
  return () => {
    subscription.unsubscribe();
  };
}, []);
```

**Q7: useMemo vs useCallback?**
```
useMemo: Memoizes values
const value = useMemo(() => compute(a, b), [a, b]);

useCallback: Memoizes functions
const fn = useCallback(() => doSomething(), []);

Actually: useCallback(fn, deps) === useMemo(() => fn, deps)
```

**Q8: When to use useReducer?**
```
Use useReducer when:
- Complex state logic
- Multiple sub-values
- Next state depends on previous
- Want to optimize performance (pass dispatch, not callbacks)

Similar to Redux, but local to component
```

**Q9: Custom Hooks naming?**
```
Must start with "use"

✅ useCustomHook
✅ useAuth
✅ useFetch

❌ customHook
❌ getUser

This allows linter to enforce rules of Hooks
```

**Q10: Can Hooks be used in class components?**
```
No. Hooks only work in:
1. Function components
2. Custom Hooks

Class components use:
- this.state
- this.setState
- Lifecycle methods
```

---

**Next**: [Events & Forms](./events-forms.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

