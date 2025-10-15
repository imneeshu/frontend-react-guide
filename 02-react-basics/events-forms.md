# Event Handling & Forms

> Handle user interactions in React

[← Back to Roadmap](../learning-roadmap.md)

---

## Event Handling

### Basic Events

```jsx
function Button() {
  const handleClick = () => {
    alert('Button clicked!');
  };
  
  return <button onClick={handleClick}>Click Me</button>;
}

// Inline
function Button() {
  return (
    <button onClick={() => alert('Clicked!')}>
      Click Me
    </button>
  );
}
```

### Common Events

```jsx
function EventsDemo() {
  return (
    <div>
      {/* Click events */}
      <button onClick={() => console.log('Clicked')}>Click</button>
      <button onDoubleClick={() => console.log('Double clicked')}>Double Click</button>
      
      {/* Mouse events */}
      <div 
        onMouseEnter={() => console.log('Mouse entered')}
        onMouseLeave={() => console.log('Mouse left')}
      >
        Hover me
      </div>
      
      {/* Keyboard events */}
      <input 
        onKeyDown={(e) => console.log('Key down:', e.key)}
        onKeyUp={(e) => console.log('Key up:', e.key)}
      />
      
      {/* Focus events */}
      <input 
        onFocus={() => console.log('Focused')}
        onBlur={() => console.log('Blurred')}
      />
    </div>
  );
}
```

### Event Object

```jsx
function EventDemo() {
  const handleClick = (event) => {
    console.log(event.target);        // Element that triggered event
    console.log(event.currentTarget); // Element with listener
    console.log(event.type);          // Event type: 'click'
    
    event.preventDefault();           // Prevent default behavior
    event.stopPropagation();          // Stop event bubbling
  };
  
  return <button onClick={handleClick}>Click</button>;
}
```

---

## Forms

### Controlled Components

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({ email, password });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      
      <input 
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
      />
      
      <button type="submit">Login</button>
    </form>
  );
}
```

### Form with Object State

```jsx
function SignupForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    age: ''
  });
  
  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        name="username"
        value={formData.username}
        onChange={handleChange}
        placeholder="Username"
      />
      
      <input 
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />
      
      <input 
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Password"
      />
      
      <input 
        name="age"
        type="number"
        value={formData.age}
        onChange={handleChange}
        placeholder="Age"
      />
      
      <button type="submit">Sign Up</button>
    </form>
  );
}
```

### Checkboxes & Radio Buttons

```jsx
function PreferencesForm() {
  const [agree, setAgree] = useState(false);
  const [gender, setGender] = useState('');
  const [hobbies, setHobbies] = useState([]);
  
  const handleHobbyChange = (hobby) => {
    if (hobbies.includes(hobby)) {
      setHobbies(hobbies.filter(h => h !== hobby));
    } else {
      setHobbies([...hobbies, hobby]);
    }
  };
  
  return (
    <form>
      {/* Checkbox */}
      <label>
        <input 
          type="checkbox"
          checked={agree}
          onChange={(e) => setAgree(e.target.checked)}
        />
        I agree to terms
      </label>
      
      {/* Radio buttons */}
      <div>
        <label>
          <input 
            type="radio"
            value="male"
            checked={gender === 'male'}
            onChange={(e) => setGender(e.target.value)}
          />
          Male
        </label>
        
        <label>
          <input 
            type="radio"
            value="female"
            checked={gender === 'female'}
            onChange={(e) => setGender(e.target.value)}
          />
          Female
        </label>
      </div>
      
      {/* Multiple checkboxes */}
      <div>
        {['Reading', 'Sports', 'Music'].map(hobby => (
          <label key={hobby}>
            <input 
              type="checkbox"
              checked={hobbies.includes(hobby)}
              onChange={() => handleHobbyChange(hobby)}
            />
            {hobby}
          </label>
        ))}
      </div>
    </form>
  );
}
```

### Select Dropdown

```jsx
function CountrySelect() {
  const [country, setCountry] = useState('');
  
  return (
    <select value={country} onChange={(e) => setCountry(e.target.value)}>
      <option value="">Select a country</option>
      <option value="usa">United States</option>
      <option value="uk">United Kingdom</option>
      <option value="india">India</option>
    </select>
  );
}
```

### Form Validation

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  
  const validate = () => {
    const newErrors = {};
    
    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!password) {
      newErrors.password = 'Password is required';
    } else if (password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    return newErrors;
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    
    const newErrors = validate();
    
    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
    } else {
      setErrors({});
      console.log('Form submitted:', { email, password });
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input 
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
        />
        {errors.email && <span className="error">{errors.email}</span>}
      </div>
      
      <div>
        <input 
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Password"
        />
        {errors.password && <span className="error">{errors.password}</span>}
      </div>
      
      <button type="submit">Login</button>
    </form>
  );
}
```

---

## Interview Questions

**Q1: Controlled vs Uncontrolled components?**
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

Prefer controlled components (more React-like)
```

**Q2: Why use onChange instead of onInput?**
```
In React, onChange works like onInput in HTML
- Fires on every change (not just on blur)
- More consistent across browsers
- React normalizes the behavior

Use onChange for controlled inputs
```

**Q3: How to prevent form submission?**
```jsx
function Form() {
  const handleSubmit = (e) => {
    e.preventDefault(); // Prevents page reload
    // Handle form data
  };
  
  return <form onSubmit={handleSubmit}>...</form>;
}
```

**Q4: Handling multiple inputs?**
```jsx
// Use name attribute and computed property
const handleChange = (e) => {
  setFormData({
    ...formData,
    [e.target.name]: e.target.value
  });
};

<input name="email" onChange={handleChange} />
<input name="password" onChange={handleChange} />
```

---

**Next**: [Advanced Hooks](../03-react-advanced/advanced-hooks.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

