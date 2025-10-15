# State & Props

> Understand data flow in React

[← Back to Roadmap](../learning-roadmap.md)

---

## Props vs State

| Props | State |
|-------|-------|
| Passed from parent | Managed within component |
| Read-only | Can be changed |
| Controlled by parent | Controlled by component |
| Similar to function parameters | Similar to variables |

---

## Props (Covered in Components)

```jsx
// Parent passes props
<UserCard name="John" age={30} />

// Child receives props
function UserCard({ name, age }) {
  return <div>{name} is {age}</div>;
}
```

---

## State with useState

### Basic useState

```jsx
import { useState } from 'react';

function Counter() {
  // Declare state variable
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

### Multiple State Variables

```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);
  
  return (
    <form>
      <input 
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <input 
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
    </form>
  );
}
```

### State with Objects

```jsx
function UserForm() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });
  
  const handleChange = (e) => {
    setUser({
      ...user,
      [e.target.name]: e.target.value
    });
  };
  
  return (
    <form>
      <input 
        name="name"
        value={user.name}
        onChange={handleChange}
      />
      <input 
        name="email"
        value={user.email}
        onChange={handleChange}
      />
    </form>
  );
}
```

### State with Arrays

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
        onChange={(e) => setInput(e.target.value)}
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

### Lifting State Up

```jsx
// Shared state lives in parent
function App() {
  const [temperature, setTemperature] = useState(0);
  
  return (
    <div>
      <TemperatureInput 
        value={temperature}
        onChange={setTemperature}
      />
      <TemperatureDisplay value={temperature} />
    </div>
  );
}

function TemperatureInput({ value, onChange }) {
  return (
    <input 
      type="number"
      value={value}
      onChange={(e) => onChange(Number(e.target.value))}
    />
  );
}

function TemperatureDisplay({ value }) {
  return (
    <p>
      {value}°C = {(value * 9/5) + 32}°F
    </p>
  );
}
```

---

## Interview Questions

**Q1: What is state?**
```
State is data that changes over time in a component.
When state changes, the component re-renders.

const [count, setCount] = useState(0);
```

**Q2: Props vs State?**
```
Props:
- Passed from parent
- Read-only
- External data

State:
- Internal to component
- Mutable (via setState)
- Changes trigger re-renders
```

**Q3: How to update state based on previous state?**
```jsx
// ❌ Wrong
setCount(count + 1);
setCount(count + 1); // Still count + 1

// ✅ Correct
setCount(prev => prev + 1);
setCount(prev => prev + 1); // Now count + 2
```

**Q4: Can we mutate state directly?**
```jsx
// ❌ Never mutate state directly
state.count = 5;
state.items.push('new');

// ✅ Always use setState
setCount(5);
setItems([...items, 'new']);
```

**Q5: What is "lifting state up"?**
```
Moving state to the closest common ancestor when multiple
components need to share the same state.

Parent holds state → passes down as props
```

---

**Next**: [React Hooks](./hooks.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

