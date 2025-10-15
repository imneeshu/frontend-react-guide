# Testing React Applications

> Ensure code quality with tests

[← Back to Roadmap](../learning-roadmap.md)

---

## Why Test?

- ✅ Catch bugs early
- ✅ Prevent regressions
- ✅ Document behavior
- ✅ Refactor with confidence

---

## Testing Tools

- **Jest**: Test runner
- **React Testing Library**: Test React components
- **Vitest**: Modern alternative to Jest

---

## Setup with Vite

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
  }
})
```

---

## Basic Test

```jsx
// Counter.jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

// Counter.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

test('renders counter', () => {
  render(<Counter />);
  expect(screen.getByText('Count: 0')).toBeInTheDocument();
});

test('increments count', () => {
  render(<Counter />);
  
  const button = screen.getByText('Increment');
  fireEvent.click(button);
  
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});
```

---

## Running Tests

```bash
# Run tests
npm test

# Watch mode
npm test -- --watch

# Coverage
npm test -- --coverage
```

---

## Common Patterns

```jsx
// Testing async operations
test('fetches and displays users', async () => {
  render(<Users />);
  
  expect(screen.getByText('Loading...')).toBeInTheDocument();
  
  const users = await screen.findByText('John Doe');
  expect(users).toBeInTheDocument();
});

// Testing user input
test('handles form submission', () => {
  const handleSubmit = vi.fn();
  render(<Form onSubmit={handleSubmit} />);
  
  const input = screen.getByLabelText('Name');
  fireEvent.change(input, { target: { value: 'John' } });
  
  const button = screen.getByText('Submit');
  fireEvent.click(button);
  
  expect(handleSubmit).toHaveBeenCalledWith({ name: 'John' });
});
```

---

**Next**: [Interview Prep](../05-interview-prep/javascript-questions.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

