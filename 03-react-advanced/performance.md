# React Performance Optimization

> Make your React apps blazing fast

[← Back to Roadmap](../learning-roadmap.md)

---

## React.memo

```jsx
// Prevents re-render if props haven't changed
const MemoizedComponent = React.memo(function MyComponent({ name, count }) {
  console.log('Rendering...');
  return <div>{name}: {count}</div>;
});

// With custom comparison
const MemoizedComponent = React.memo(
  MyComponent,
  (prevProps, nextProps) => {
    return prevProps.id === nextProps.id;
  }
);
```

---

## useMemo

```jsx
import { useMemo } from 'react';

function ProductList({ products, filter }) {
  // Only recalculate when dependencies change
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

```jsx
import { useCallback } from 'react';

function Parent() {
  const [count, setCount] = useState(0);
  
  // Memoize function
  const handleClick = useCallback(() => {
    console.log('Clicked!');
  }, []); // Dependencies
  
  return <Child onClick={handleClick} />;
}

const Child = React.memo(({ onClick }) => {
  console.log('Child rendered');
  return <button onClick={onClick}>Click</button>;
});
```

---

## Code Splitting

```jsx
import { lazy, Suspense } from 'react';

// Lazy load components
const Dashboard = lazy(() => import('./Dashboard'));
const Settings = lazy(() => import('./Settings'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

---

## Virtualization (Long Lists)

```bash
npm install react-window
```

```jsx
import { FixedSizeList } from 'react-window';

function VirtualList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

---

## Image Optimization

```jsx
// Lazy loading
<img src="image.jpg" loading="lazy" alt="Description" />

// Responsive images
<img 
  srcSet="
    small.jpg 480w,
    medium.jpg 768w,
    large.jpg 1080w
  "
  sizes="(max-width: 600px) 480px, 1080px"
  src="medium.jpg"
  alt="Responsive"
/>

// Modern formats
<picture>
  <source srcSet="image.webp" type="image/webp" />
  <source srcSet="image.jpg" type="image/jpeg" />
  <img src="image.jpg" alt="Fallback" />
</picture>
```

---

## Debouncing & Throttling

```jsx
import { useState, useCallback } from 'react';
import { debounce } from 'lodash';

function SearchInput() {
  const [query, setQuery] = useState('');
  
  // Debounce API call
  const debouncedSearch = useCallback(
    debounce((value) => {
      // API call here
      console.log('Searching:', value);
    }, 500),
    []
  );
  
  const handleChange = (e) => {
    setQuery(e.target.value);
    debouncedSearch(e.target.value);
  };
  
  return <input value={query} onChange={handleChange} />;
}
```

---

## Key Performance Metrics

- **FCP** (First Contentful Paint): < 1.8s
- **LCP** (Largest Contentful Paint): < 2.5s
- **TTI** (Time to Interactive): < 3.8s
- **CLS** (Cumulative Layout Shift): < 0.1

Use **Chrome DevTools** and **Lighthouse** to measure!

---

**Next**: [Patterns & Best Practices](./patterns.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

