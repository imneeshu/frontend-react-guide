# TypeScript with React

> Add type safety to your React applications

[← Back to Roadmap](../learning-roadmap.md)

---

## Why TypeScript?

✅ **Catch errors early** (at compile time, not runtime)
✅ **Better autocomplete** in IDE
✅ **Self-documenting code** (types as documentation)
✅ **Easier refactoring**
✅ **Industry standard** (most companies use it)

---

## Setup

```bash
# Create new React + TypeScript project with Vite
npm create vite@latest my-app -- --template react-ts

cd my-app
npm install
npm run dev
```

---

## Basic Types

```typescript
// Primitives
let name: string = 'John';
let age: number = 30;
let isActive: boolean = true;
let value: null = null;
let data: undefined = undefined;

// Arrays
let numbers: number[] = [1, 2, 3];
let names: string[] = ['John', 'Jane'];
let mixed: (string | number)[] = [1, 'two', 3];

// Objects
let user: {
  name: string;
  age: number;
  email?: string; // Optional property
} = {
  name: 'John',
  age: 30
};

// Any (avoid using)
let anything: any = 'hello';
anything = 123; // No error

// Unknown (safer than any)
let value: unknown = 'hello';
if (typeof value === 'string') {
  console.log(value.toUpperCase());
}
```

---

## Interfaces and Types

```typescript
// Interface
interface User {
  id: number;
  name: string;
  email: string;
  age?: number; // Optional
  readonly createdAt: Date; // Read-only
}

// Type alias
type User = {
  id: number;
  name: string;
  email: string;
};

// Extend interface
interface Admin extends User {
  role: 'admin' | 'superadmin';
  permissions: string[];
}

// Union types
type Status = 'loading' | 'success' | 'error';

type ID = string | number;

// Intersection types
type Employee = User & {
  employeeId: string;
  department: string;
};
```

---

## React Components

### Function Component

```tsx
import { FC } from 'react';

// Method 1: FC (Function Component)
interface Props {
  name: string;
  age: number;
  onUpdate?: (name: string) => void;
}

const UserCard: FC<Props> = ({ name, age, onUpdate }) => {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      {onUpdate && (
        <button onClick={() => onUpdate('New Name')}>
          Update
        </button>
      )}
    </div>
  );
};

// Method 2: Regular function (preferred)
interface Props {
  title: string;
  count: number;
}

function Counter({ title, count }: Props) {
  return (
    <div>
      <h1>{title}</h1>
      <p>{count}</p>
    </div>
  );
}

// With children
interface Props {
  children: React.ReactNode;
  title: string;
}

function Card({ children, title }: Props) {
  return (
    <div>
      <h2>{title}</h2>
      {children}
    </div>
  );
}
```

---

## Hooks with TypeScript

### useState

```tsx
import { useState } from 'react';

// Type inferred
const [count, setCount] = useState(0); // number

// Explicit type
const [name, setName] = useState<string>('');

// With object
interface User {
  name: string;
  age: number;
}

const [user, setUser] = useState<User | null>(null);

// Update user
setUser({ name: 'John', age: 30 });

// Array
const [items, setItems] = useState<string[]>([]);
```

### useEffect

```tsx
import { useEffect } from 'react';

useEffect(() => {
  // Effect logic
  
  return () => {
    // Cleanup
  };
}, [dependency]);

// Fetch data
useEffect(() => {
  async function fetchData() {
    const response = await fetch('/api/users');
    const data: User[] = await response.json();
    setUsers(data);
  }
  
  fetchData();
}, []);
```

### useRef

```tsx
import { useRef } from 'react';

// DOM element
const inputRef = useRef<HTMLInputElement>(null);

const focusInput = () => {
  inputRef.current?.focus();
};

return <input ref={inputRef} />;

// Mutable value
const countRef = useRef<number>(0);
countRef.current = 10;
```

### useContext

```tsx
import { createContext, useContext } from 'react';

interface User {
  name: string;
  email: string;
}

interface UserContextType {
  user: User | null;
  login: (user: User) => void;
  logout: () => void;
}

const UserContext = createContext<UserContextType | undefined>(undefined);

function useUser() {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within UserProvider');
  }
  return context;
}
```

---

## Event Types

```tsx
// Button click
function handleClick(event: React.MouseEvent<HTMLButtonElement>) {
  console.log(event.currentTarget);
}

<button onClick={handleClick}>Click</button>

// Input change
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  console.log(event.target.value);
}

<input onChange={handleChange} />

// Form submit
function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
  event.preventDefault();
  // Handle form
}

<form onSubmit={handleSubmit}>...</form>

// Common event types
React.MouseEvent<HTMLElement>
React.ChangeEvent<HTMLInputElement>
React.FocusEvent<HTMLInputElement>
React.KeyboardEvent<HTMLInputElement>
React.FormEvent<HTMLFormElement>
```

---

## Typing Props

### Children

```tsx
interface Props {
  children: React.ReactNode; // Anything renderable
}

// Or more specific
interface Props {
  children: JSX.Element; // Single React element
  children: JSX.Element[]; // Array of elements
  children: string; // Text only
}
```

### Optional Props

```tsx
interface Props {
  required: string;
  optional?: number;
  callback?: (value: string) => void;
}

// Default values
function Component({ 
  required,
  optional = 0,
  callback 
}: Props) {
  return <div>{required}</div>;
}
```

### Style Props

```tsx
interface Props {
  style?: React.CSSProperties;
  className?: string;
}

function Component({ style, className }: Props) {
  return <div style={style} className={className} />;
}
```

---

## Custom Hooks

```tsx
import { useState, useEffect } from 'react';

// Return type inferred
function useCounter(initialValue: number = 0) {
  const [count, setCount] = useState(initialValue);
  
  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);
  const reset = () => setCount(initialValue);
  
  return { count, increment, decrement, reset };
}

// Explicit return type
interface UseFetchResult<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

function useFetch<T>(url: string): UseFetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);
  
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
interface User {
  id: number;
  name: string;
}

const { data, loading } = useFetch<User[]>('/api/users');
```

---

## Generics

```tsx
// Generic function
function identity<T>(value: T): T {
  return value;
}

identity<string>('hello'); // Returns string
identity<number>(42); // Returns number

// Generic component
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}

function List<T>({ items, renderItem }: ListProps<T>) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// Usage
interface User {
  id: number;
  name: string;
}

<List<User>
  items={users}
  renderItem={(user) => <span>{user.name}</span>}
/>
```

---

## Common Patterns

### Form Handling

```tsx
interface FormData {
  name: string;
  email: string;
  age: number;
}

function SignupForm() {
  const [formData, setFormData] = useState<FormData>({
    name: '',
    email: '',
    age: 0
  });
  
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };
  
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log(formData);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        name="name"
        value={formData.name}
        onChange={handleChange}
      />
    </form>
  );
}
```

### API Responses

```tsx
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

interface User {
  id: number;
  name: string;
}

async function getUsers(): Promise<User[]> {
  const response = await fetch('/api/users');
  const data: ApiResponse<User[]> = await response.json();
  return data.data;
}
```

---

## Tips

### 1. Start Strict

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

### 2. Avoid `any`

```typescript
// ❌ Bad
const data: any = fetchData();

// ✅ Good
interface Data {
  id: number;
  name: string;
}
const data: Data = fetchData();

// ✅ If truly unknown type
const data: unknown = fetchData();
```

### 3. Use Type Inference

```typescript
// ❌ Unnecessary type annotation
const count: number = 0;

// ✅ Let TypeScript infer
const count = 0; // Inferred as number
```

---

## Interview Questions

**Q: TypeScript vs JavaScript?**
```
TypeScript: Superset of JavaScript with static typing
JavaScript: Dynamic typing

TypeScript compiles to JavaScript
Catches errors at compile time
Better tooling (autocomplete, refactoring)
```

**Q: Interface vs Type?**
```
Both define object shapes.

Interface:
- Can be extended
- Can be merged (declaration merging)
- Better for objects

Type:
- More flexible (unions, tuples, primitives)
- Can't be merged
- Better for complex types

Recommendation: Use interface for objects, type for everything else
```

**Q: What is `any`?**
```
Type that disables type checking.

Avoid using - defeats purpose of TypeScript!

Use `unknown` instead if type is truly unknown.
```

---

**Resources:**
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

**Next**: [API Integration](./api-integration.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

