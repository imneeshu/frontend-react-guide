# React Router

> Navigation for single-page applications

[← Back to Roadmap](../learning-roadmap.md)

---

## Installation

```bash
npm install react-router-dom
```

---

## Basic Setup

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/contact">Contact</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

function Home() {
  return <h1>Home Page</h1>;
}

function NotFound() {
  return <h1>404 - Page Not Found</h1>;
}
```

---

## Dynamic Routes

```jsx
import { useParams } from 'react-router-dom';

function App() {
  return (
    <Routes>
      <Route path="/users/:id" element={<UserProfile />} />
      <Route path="/products/:category/:id" element={<Product />} />
    </Routes>
  );
}

function UserProfile() {
  const { id } = useParams();
  
  return <h1>User Profile: {id}</h1>;
}

function Product() {
  const { category, id } = useParams();
  
  return (
    <div>
      <h1>Product {id}</h1>
      <p>Category: {category}</p>
    </div>
  );
}
```

---

## Nested Routes

```jsx
function App() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        <Route index element={<Home />} />
        <Route path="about" element={<About />} />
        <Route path="products" element={<Products />}>
          <Route index element={<ProductList />} />
          <Route path=":id" element={<ProductDetail />} />
        </Route>
      </Route>
    </Routes>
  );
}

import { Outlet } from 'react-router-dom';

function Layout() {
  return (
    <div>
      <header>My Site</header>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <main>
        <Outlet /> {/* Child routes render here */}
      </main>
      <footer>© 2025</footer>
    </div>
  );
}
```

---

## Navigation

```jsx
import { useNavigate, Navigate } from 'react-router-dom';

// Programmatic navigation
function LoginForm() {
  const navigate = useNavigate();
  
  const handleSubmit = () => {
    // Login logic...
    navigate('/dashboard');
    // navigate('/dashboard', { replace: true }); // Replace history
    // navigate(-1); // Go back
  };
  
  return <button onClick={handleSubmit}>Login</button>;
}

// Redirect component
function ProtectedRoute({ user, children }) {
  if (!user) {
    return <Navigate to="/login" replace />;
  }
  
  return children;
}

// Usage
<Route 
  path="/dashboard" 
  element={
    <ProtectedRoute user={user}>
      <Dashboard />
    </ProtectedRoute>
  } 
/>
```

---

## Query Parameters

```jsx
import { useSearchParams } from 'react-router-dom';

function SearchResults() {
  const [searchParams, setSearchParams] = useSearchParams();
  
  const query = searchParams.get('q');
  const page = searchParams.get('page') || '1';
  
  const updateSearch = (newQuery) => {
    setSearchParams({ q: newQuery, page: '1' });
  };
  
  return (
    <div>
      <p>Searching for: {query}</p>
      <p>Page: {page}</p>
      
      <button onClick={() => updateSearch('react')}>
        Search React
      </button>
    </div>
  );
}

// URL: /search?q=react&page=1
```

---

## Protected Routes

```jsx
function ProtectedRoute({ children }) {
  const { user } = useAuth();
  
  if (!user) {
    return <Navigate to="/login" />;
  }
  
  return children;
}

function App() {
  return (
    <Routes>
      <Route path="/login" element={<Login />} />
      
      <Route 
        path="/dashboard" 
        element={
          <ProtectedRoute>
            <Dashboard />
          </ProtectedRoute>
        } 
      />
    </Routes>
  );
}
```

---

## Active Links

```jsx
import { NavLink } from 'react-router-dom';

function Navigation() {
  return (
    <nav>
      <NavLink 
        to="/" 
        className={({ isActive }) => isActive ? 'active' : ''}
      >
        Home
      </NavLink>
      
      <NavLink 
        to="/about"
        style={({ isActive }) => ({
          color: isActive ? 'red' : 'black'
        })}
      >
        About
      </NavLink>
    </nav>
  );
}

// CSS
.active {
  font-weight: bold;
  color: blue;
}
```

---

## Interview Questions

**Q: BrowserRouter vs HashRouter?**
```
BrowserRouter:
- Clean URLs: /about
- Requires server configuration
- Use in production

HashRouter:
- Hash URLs: /#/about
- Works without server config
- Use for testing only
```

**Q: Link vs NavLink vs useNavigate?**
```jsx
Link: Basic navigation
<Link to="/about">About</Link>

NavLink: Navigation with active state
<NavLink to="/about">About</NavLink>

useNavigate: Programmatic navigation
const navigate = useNavigate();
navigate('/about');
```

**Q: How to pass state in navigation?**
```jsx
// Pass state
navigate('/profile', { state: { from: '/dashboard' } });

// Receive state
import { useLocation } from 'react-router-dom';

const location = useLocation();
console.log(location.state.from); // '/dashboard'
```

---

**Next**: [Performance Optimization](./performance.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

