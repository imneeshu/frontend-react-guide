# React Patterns & Best Practices

> Write better React code

[← Back to Roadmap](../learning-roadmap.md)

---

## Component Patterns

### Container/Presentational Pattern

```jsx
// Container (logic)
function UserContainer() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchUser().then(data => {
      setUser(data);
      setLoading(false);
    });
  }, []);
  
  return <UserPresentation user={user} loading={loading} />;
}

// Presentational (UI only)
function UserPresentation({ user, loading }) {
  if (loading) return <div>Loading...</div>;
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

---

### Compound Components

```jsx
function Tabs({ children }) {
  const [activeIndex, setActiveIndex] = useState(0);
  
  return (
    <div>
      {React.Children.map(children, (child, index) => {
        return React.cloneElement(child, {
          active: index === activeIndex,
          onClick: () => setActiveIndex(index)
        });
      })}
    </div>
  );
}

Tabs.Tab = function Tab({ children, active, onClick }) {
  return (
    <button 
      className={active ? 'active' : ''}
      onClick={onClick}
    >
      {children}
    </button>
  );
};

// Usage
<Tabs>
  <Tabs.Tab>Tab 1</Tabs.Tab>
  <Tabs.Tab>Tab 2</Tabs.Tab>
  <Tabs.Tab>Tab 3</Tabs.Tab>
</Tabs>
```

---

### Render Props

```jsx
function DataFetcher({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, [url]);
  
  return render({ data, loading });
}

// Usage
<DataFetcher 
  url="/api/users"
  render={({ data, loading }) => (
    loading ? <div>Loading...</div> : <UserList users={data} />
  )}
/>
```

---

### Higher-Order Components (HOC)

```jsx
function withAuth(Component) {
  return function AuthComponent(props) {
    const { user } = useAuth();
    
    if (!user) {
      return <Navigate to="/login" />;
    }
    
    return <Component {...props} user={user} />;
  };
}

// Usage
const ProtectedDashboard = withAuth(Dashboard);
```

---

## Error Boundaries

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Error:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h1>Something went wrong</h1>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

---

## Best Practices

### 1. Component Structure

```jsx
// ✅ Good structure
function UserProfile({ userId }) {
  // 1. Hooks
  const [user, setUser] = useState(null);
  const navigate = useNavigate();
  
  // 2. Effects
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, [userId]);
  
  // 3. Event handlers
  const handleEdit = () => {
    navigate(`/edit/${userId}`);
  };
  
  // 4. Early returns
  if (!user) return <Loading />;
  
  // 5. Render
  return (
    <div>
      <h1>{user.name}</h1>
      <button onClick={handleEdit}>Edit</button>
    </div>
  );
}
```

### 2. Prop Types (or TypeScript)

```jsx
import PropTypes from 'prop-types';

function UserCard({ name, age, onUpdate }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}

UserCard.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number.isRequired,
  onUpdate: PropTypes.func
};
```

### 3. Key Props

```jsx
// ✅ Good - stable unique ID
{users.map(user => (
  <UserCard key={user.id} user={user} />
))}

// ❌ Bad - index can cause issues
{users.map((user, index) => (
  <UserCard key={index} user={user} />
))}
```

### 4. Avoid Inline Functions (when needed)

```jsx
// ❌ Creates new function on every render
<button onClick={() => handleClick(id)}>Click</button>

// ✅ Use useCallback for complex components
const handleClick = useCallback(() => {
  doSomething(id);
}, [id]);

<MemoizedButton onClick={handleClick} />
```

---

**Next**: [Interview Prep](../05-interview-prep/javascript-questions.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

