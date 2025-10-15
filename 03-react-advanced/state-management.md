# State Management in React

> Managing state in large applications

[← Back to Roadmap](../learning-roadmap.md)

---

## Options Overview

```
Small App (< 5 components):
└─ useState + Props

Medium App (5-20 components):
└─ Context API + useReducer
└─ Zustand

Large App (20+ components, complex state):
└─ Redux Toolkit
└─ MobX
└─ Jotai

Server State (API data):
└─ React Query (TanStack Query)
└─ SWR
└─ Apollo Client (for GraphQL)
```

---

## Context API

### Basic Setup

```jsx
import { createContext, useContext, useState } from 'react';

// 1. Create Context
const UserContext = createContext();

// 2. Provider Component
function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  
  const login = (userData) => setUser(userData);
  const logout = () => setUser(null);
  
  return (
    <UserContext.Provider value={{ user, login, logout }}>
      {children}
    </UserContext.Provider>
  );
}

// 3. Custom Hook
function useUser() {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within UserProvider');
  }
  return context;
}

// 4. Usage
function App() {
  return (
    <UserProvider>
      <Dashboard />
    </UserProvider>
  );
}

function Dashboard() {
  const { user, logout } = useUser();
  
  return (
    <div>
      <p>Welcome, {user?.name}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

---

## Context + useReducer

```jsx
// For complex state logic
const initialState = {
  user: null,
  theme: 'light',
  language: 'en'
};

function appReducer(state, action) {
  switch (action.type) {
    case 'LOGIN':
      return { ...state, user: action.payload };
    case 'LOGOUT':
      return { ...state, user: null };
    case 'TOGGLE_THEME':
      return { ...state, theme: state.theme === 'light' ? 'dark' : 'light' };
    default:
      return state;
  }
}

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, initialState);
  
  return (
    <AppContext.Provider value={{ state, dispatch }}>
      {children}
    </AppContext.Provider>
  );
}

// Usage
function Component() {
  const { state, dispatch } = useContext(AppContext);
  
  return (
    <button onClick={() => dispatch({ type: 'TOGGLE_THEME' })}>
      {state.theme}
    </button>
  );
}
```

---

## Zustand (Modern, Simple)

```bash
npm install zustand
```

```jsx
import create from 'zustand';

// Define store
const useStore = create((set) => ({
  count: 0,
  user: null,
  
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  
  setUser: (user) => set({ user }),
  logout: () => set({ user: null })
}));

// Usage
function Counter() {
  const count = useStore((state) => state.count);
  const increment = useStore((state) => state.increment);
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
    </div>
  );
}

// With TypeScript
interface StoreState {
  count: number;
  increment: () => void;
}

const useStore = create<StoreState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 }))
}));
```

---

## Redux Toolkit (For Large Apps)

```bash
npm install @reduxjs/toolkit react-redux
```

```jsx
// store/counterSlice.js
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1; // Immer allows "mutations"
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;

// store/index.js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});

// App.jsx
import { Provider } from 'react-redux';
import { store } from './store';

function App() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}

// Component
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './store/counterSlice';

function Counter() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

---

## React Query (Server State)

```bash
npm install @tanstack/react-query
```

```jsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';

// Setup
const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Users />
    </QueryClientProvider>
  );
}

// Usage
function Users() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(res => res.json()),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
  
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <ul>
      {data.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// Mutations
import { useMutation, useQueryClient } from '@tanstack/react-query';

function AddUser() {
  const queryClient = useQueryClient();
  
  const mutation = useMutation({
    mutationFn: (newUser) => {
      return fetch('/api/users', {
        method: 'POST',
        body: JSON.stringify(newUser)
      });
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    }
  });
  
  return (
    <button onClick={() => mutation.mutate({ name: 'John' })}>
      Add User
    </button>
  );
}
```

---

## When to Use What?

### Context API
**Use when:**
- Small to medium apps
- Infrequent updates
- Theme, auth, language

**Avoid when:**
- Frequent updates (performance)
- Very large apps

### Zustand
**Use when:**
- Want simplicity
- Medium apps
- Don't need Redux complexity

### Redux Toolkit
**Use when:**
- Large, complex apps
- Need debugging tools
- Many developers on team
- Predictable state updates

### React Query
**Use when:**
- Dealing with server data
- Need caching
- Need automatic refetching
- Background updates

---

## Best Practices

1. **Separate Client and Server State**
   ```
   Client State (UI): Context/Zustand/Redux
   Server State (API): React Query/SWR
   ```

2. **Keep State Close to Where It's Used**
   ```
   Local state > Context > Global store
   ```

3. **Use TypeScript**
   ```tsx
   interface User {
     id: number;
     name: string;
   }
   
   const [user, setUser] = useState<User | null>(null);
   ```

4. **Don't Overuse Global State**
   ```
   ❌ Everything in Redux
   ✅ Only shared state in Redux
   ```

---

**Next**: [React Router](./routing.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

