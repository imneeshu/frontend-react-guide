# Components & JSX

> Learn to build reusable React components

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [Function Components](#function-components)
2. [Component Composition](#component-composition)
3. [Props](#props)
4. [Children Prop](#children-prop)
5. [Conditional Rendering](#conditional-rendering)
6. [Lists & Keys](#lists--keys)
7. [Interview Questions](#interview-questions)

---

## Function Components

### Basic Function Component

```jsx
// Simple component
function Welcome() {
  return <h1>Hello, React!</h1>;
}

// With const (arrow function)
const Welcome = () => {
  return <h1>Hello, React!</h1>;
};

// Implicit return (one-liner)
const Welcome = () => <h1>Hello, React!</h1>;
```

### Exporting Components

```jsx
// Named export
export function Welcome() {
  return <h1>Hello!</h1>;
}

// Default export (one per file)
export default function Welcome() {
  return <h1>Hello!</h1>;
}

// Export at end
function Welcome() {
  return <h1>Hello!</h1>;
}
export default Welcome;
```

### Importing Components

```jsx
// Default import
import Welcome from './Welcome';

// Named import
import { Welcome } from './Welcome';

// Import multiple
import { Welcome, Goodbye } from './components';
```

---

## Component Composition

### Building with Components

```jsx
// Small components
function Header() {
  return (
    <header>
      <h1>My Website</h1>
      <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
      </nav>
    </header>
  );
}

function Footer() {
  return (
    <footer>
      <p>&copy; 2025 My Website</p>
    </footer>
  );
}

function MainContent() {
  return (
    <main>
      <h2>Welcome!</h2>
      <p>This is the main content.</p>
    </main>
  );
}

// Composed App
function App() {
  return (
    <div className="App">
      <Header />
      <MainContent />
      <Footer />
    </div>
  );
}
```

### Nested Components

```jsx
function UserCard({ user }) {
  return (
    <div className="user-card">
      <Avatar url={user.avatar} />
      <UserInfo name={user.name} email={user.email} />
      <UserStats posts={user.posts} followers={user.followers} />
    </div>
  );
}

function Avatar({ url }) {
  return <img src={url} alt="Avatar" className="avatar" />;
}

function UserInfo({ name, email }) {
  return (
    <div className="user-info">
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}

function UserStats({ posts, followers }) {
  return (
    <div className="stats">
      <span>{posts} posts</span>
      <span>{followers} followers</span>
    </div>
  );
}
```

---

## Props

### Passing Props

```jsx
// Parent component
function App() {
  return (
    <div>
      <Welcome name="John" age={30} />
      <Welcome name="Jane" age={25} />
    </div>
  );
}

// Child component
function Welcome(props) {
  return (
    <div>
      <h1>Hello, {props.name}!</h1>
      <p>You are {props.age} years old.</p>
    </div>
  );
}
```

### Destructuring Props

```jsx
// Without destructuring
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// With destructuring (cleaner)
function Welcome({ name, age }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
    </div>
  );
}

// With default values
function Welcome({ name = 'Guest', age = 0 }) {
  return <h1>Hello, {name}!</h1>;
}
```

### Different Prop Types

```jsx
function Demo() {
  return (
    <MyComponent
      // String
      name="John"
      
      // Number
      age={30}
      
      // Boolean
      isActive={true}
      isAdmin  // Shorthand for isAdmin={true}
      
      // Array
      items={[1, 2, 3]}
      
      // Object
      user={{ name: 'John', age: 30 }}
      
      // Function
      onClick={() => console.log('Clicked')}
      
      // JSX
      icon={<Icon />}
    />
  );
}

function MyComponent({ name, age, isActive, items, user, onClick }) {
  return <div onClick={onClick}>{name}</div>;
}
```

### Props are Read-Only

```jsx
function Welcome({ name }) {
  // ❌ Never modify props
  // name = 'Changed'; // Error!
  
  // ✅ Props are read-only
  return <h1>Hello, {name}!</h1>;
}
```

---

## Children Prop

### Using children

```jsx
// Card component that wraps content
function Card({ children }) {
  return (
    <div className="card">
      <div className="card-content">
        {children}
      </div>
    </div>
  );
}

// Usage
function App() {
  return (
    <Card>
      <h2>Card Title</h2>
      <p>Card content goes here.</p>
      <button>Click me</button>
    </Card>
  );
}
```

### Layout Components

```jsx
function Container({ children }) {
  return (
    <div className="container">
      {children}
    </div>
  );
}

function Section({ title, children }) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}

// Usage
function App() {
  return (
    <Container>
      <Section title="About">
        <p>About content...</p>
      </Section>
      <Section title="Services">
        <ul>
          <li>Service 1</li>
          <li>Service 2</li>
        </ul>
      </Section>
    </Container>
  );
}
```

---

## Conditional Rendering

### Using If/Else

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please sign in.</h1>;
}
```

### Using Ternary Operator

```jsx
function Greeting({ isLoggedIn, username }) {
  return (
    <div>
      {isLoggedIn ? (
        <h1>Welcome back, {username}!</h1>
      ) : (
        <h1>Please sign in.</h1>
      )}
    </div>
  );
}
```

### Using && (Logical AND)

```jsx
function Notifications({ count }) {
  return (
    <div>
      <h1>Notifications</h1>
      {count > 0 && (
        <p>You have {count} new notifications</p>
      )}
    </div>
  );
}
```

### Multiple Conditions

```jsx
function UserStatus({ status }) {
  return (
    <div>
      {status === 'loading' && <p>Loading...</p>}
      {status === 'error' && <p>Error occurred!</p>}
      {status === 'success' && <p>Success!</p>}
    </div>
  );
}

// Or with switch
function UserStatus({ status }) {
  let message;
  
  switch(status) {
    case 'loading':
      message = <p>Loading...</p>;
      break;
    case 'error':
      message = <p>Error occurred!</p>;
      break;
    case 'success':
      message = <p>Success!</p>;
      break;
    default:
      message = null;
  }
  
  return <div>{message}</div>;
}
```

---

## Lists & Keys

### Rendering Lists

```jsx
function TodoList() {
  const todos = [
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build project', completed: false },
    { id: 3, text: 'Get job', completed: true }
  ];
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          {todo.text}
          {todo.completed && ' ✓'}
        </li>
      ))}
    </ul>
  );
}
```

### Extracting List Items

```jsx
function TodoItem({ todo }) {
  return (
    <li className={todo.completed ? 'completed' : ''}>
      <span>{todo.text}</span>
      {todo.completed && <span> ✓</span>}
    </li>
  );
}

function TodoList() {
  const todos = [
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build project', completed: false },
    { id: 3, text: 'Get job', completed: true }
  ];
  
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}
```

### Key Rules

```jsx
// ✅ Good: Unique, stable ID
{todos.map(todo => (
  <li key={todo.id}>{todo.text}</li>
))}

// ⚠️ Acceptable: If list is static and never reorders
{todos.map((todo, index) => (
  <li key={index}>{todo.text}</li>
))}

// ❌ Bad: Random keys change on every render
{todos.map(todo => (
  <li key={Math.random()}>{todo.text}</li>
))}
```

### Filtering Lists

```jsx
function TodoList({ filter }) {
  const todos = [
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build project', completed: false },
    { id: 3, text: 'Get job', completed: true }
  ];
  
  const filteredTodos = todos.filter(todo => {
    if (filter === 'completed') return todo.completed;
    if (filter === 'active') return !todo.completed;
    return true; // 'all'
  });
  
  return (
    <ul>
      {filteredTodos.map(todo => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}
```

---

## Interview Questions

**Q1: What are components?**
```
Reusable, independent pieces of UI. Like JavaScript functions
that accept inputs (props) and return React elements describing
what should appear on the screen.

function Welcome({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

**Q2: Function vs Class components?**
```jsx
// Function Component (Modern, use this)
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// Class Component (Legacy)
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

Function components with Hooks are the modern standard.
```

**Q3: What are props?**
```
Props (properties) are arguments passed to React components.
They're read-only and flow from parent to child (one-way).

// Parent
<Welcome name="John" age={30} />

// Child
function Welcome({ name, age }) {
  return <h1>Hello, {name}!</h1>;
}
```

**Q4: Can you modify props?**
```
No! Props are read-only.

function Welcome({ name }) {
  // ❌ Error
  // name = 'Changed';
  
  // ✅ Use state for mutable data
  return <h1>{name}</h1>;
}

Rule: All React components must act like pure functions
with respect to their props.
```

**Q5: What is the children prop?**
```jsx
// Anything between opening and closing tags becomes 'children'
<Card>
  <h1>Title</h1>
  <p>Content</p>
</Card>

function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}
```

**Q6: What are keys in React?**
```jsx
Keys help React identify which items changed, added, or removed.

{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

Rules:
1. Must be unique among siblings
2. Stable (same item = same key)
3. Don't use array index if list can reorder
```

**Q7: Why not use index as key?**
```jsx
// ⚠️ Problem with index as key:
const items = ['A', 'B', 'C'];
{items.map((item, index) => (
  <div key={index}>{item}</div>
))}

If items reorder: ['B', 'A', 'C']
React thinks 'A' changed to 'B', 'B' changed to 'A'
Instead of: 'A' and 'B' swapped positions

Result: Inefficient updates, possible bugs with state
```

**Q8: Conditional rendering methods?**
```jsx
// 1. if/else
if (isLoggedIn) {
  return <Dashboard />;
}
return <Login />;

// 2. Ternary
{isLoggedIn ? <Dashboard /> : <Login />}

// 3. Logical AND
{isLoggedIn && <Dashboard />}

// 4. Variable
const content = isLoggedIn ? <Dashboard /> : <Login />;
return <div>{content}</div>;
```

**Q9: What is component composition?**
```
Building complex UIs by combining smaller, simple components.

function App() {
  return (
    <div>
      <Header />
      <Sidebar />
      <MainContent />
      <Footer />
    </div>
  );
}

Benefits: Reusability, maintainability, testability
```

**Q10: Pure components?**
```
Pure components always render the same output for the same props.

// Pure (no side effects, deterministic)
function Welcome({ name }) {
  return <h1>Hello, {name}</h1>;
}

// Not pure (random, uses external state)
function RandomNumber() {
  return <p>{Math.random()}</p>;
}
```

---

## Practice Exercises

### Exercise 1: User Card
Create a UserCard component with:
- Avatar image
- Name, email
- Bio
- Follow button

### Exercise 2: Product Grid
Build a ProductGrid showing:
- List of products
- Each with image, name, price
- Filter by category

### Exercise 3: Comment Section
Create:
- Comment component (author, text, timestamp)
- CommentList (list of comments)
- Nested replies support

### Exercise 4: Navigation Menu
Build a responsive nav with:
- Logo
- Menu items (from array)
- Active state highlighting
- Mobile hamburger menu

---

## Resources

- [React Components](https://react.dev/learn/your-first-component)
- [Passing Props](https://react.dev/learn/passing-props-to-a-component)
- [Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [Rendering Lists](https://react.dev/learn/rendering-lists)

---

**Next Step**: [State & Props](./state-props.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

