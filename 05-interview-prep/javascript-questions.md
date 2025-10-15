# JavaScript Interview Questions

> Master JavaScript interviews - most commonly asked questions

[← Back to Roadmap](../learning-roadmap.md)

---

## 🔥 Most Important Questions

### 1. What is JavaScript? What are its features?

**Answer:**
```
JavaScript is a high-level, interpreted, dynamically-typed programming language.

Key Features:
- Runs in browsers (client-side) and servers (Node.js)
- Event-driven and asynchronous
- Supports functional, object-oriented, and imperative programming
- Dynamic typing
- First-class functions
- Prototype-based inheritance
```

---

### 2. Var vs Let vs Const

**Answer:**
```javascript
// var: Function-scoped, can be redeclared, hoisted
var x = 1;
var x = 2; // ✅ Allowed

// let: Block-scoped, cannot be redeclared, not initialized during hoisting
let y = 1;
// let y = 2; // ❌ Error

// const: Block-scoped, cannot be reassigned, must be initialized
const z = 1;
// z = 2; // ❌ Error

// Note: const objects/arrays can be mutated
const arr = [1, 2];
arr.push(3); // ✅ Allowed (mutating, not reassigning)
```

**When to use:**
- Use `const` by default
- Use `let` when you need to reassign
- Never use `var`

---

### 3. What is Hoisting?

**Answer:**
```javascript
// Variables and functions are "moved" to top of scope during compilation

console.log(x); // undefined (not error!)
var x = 5;

// Equivalent to:
var x;
console.log(x);
x = 5;

// Function declarations are fully hoisted
greet(); // ✅ Works
function greet() {
  console.log('Hello');
}

// let/const are hoisted but in "temporal dead zone"
console.log(y); // ❌ ReferenceError
let y = 5;
```

---

### 4. == vs ===

**Answer:**
```javascript
// == (loose equality): Type coercion
5 == '5'        // true
0 == false      // true
null == undefined // true

// === (strict equality): No type coercion
5 === '5'       // false
0 === false     // false
null === undefined // false

// Always use === and !==
```

---

### 5. What is Closure?

**Answer:**
```javascript
// Function that remembers variables from its outer scope

function outer() {
  let count = 0;
  
  return function inner() {
    count++;
    return count;
  };
}

const counter = outer();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3

// 'inner' has access to 'count' even after 'outer' has finished
```

**Use Cases:**
- Data privacy
- Function factories
- Event handlers
- Callbacks

---

### 6. What is 'this' keyword?

**Answer:**
```javascript
// 'this' refers to the object that calls the function

const obj = {
  name: 'John',
  greet() {
    console.log(this.name); // 'John'
  }
};

obj.greet(); // 'this' is obj

// Arrow functions don't have their own 'this'
const obj2 = {
  name: 'Jane',
  greet: () => {
    console.log(this.name); // undefined (or global)
  }
};

// Explicit binding
function greet() {
  console.log(this.name);
}

const person = { name: 'Alice' };
greet.call(person);   // 'Alice'
greet.apply(person);  // 'Alice'
const boundGreet = greet.bind(person);
boundGreet();         // 'Alice'
```

---

### 7. Call, Apply, Bind

**Answer:**
```javascript
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}

const person = { name: 'John' };

// call: Invoke immediately, arguments separately
greet.call(person, 'Hello', '!'); // "Hello, John!"

// apply: Invoke immediately, arguments as array
greet.apply(person, ['Hi', '?']); // "Hi, John?"

// bind: Returns new function, doesn't invoke
const boundGreet = greet.bind(person, 'Hey');
boundGreet('!!!'); // "Hey, John!!!"
```

---

### 8. Arrow Functions vs Regular Functions

**Answer:**
```javascript
// Regular function
function regular() {
  console.log(this);
  console.log(arguments);
}

// Arrow function
const arrow = () => {
  console.log(this);      // Inherits from parent scope
  console.log(arguments); // ❌ ReferenceError
};

// Key differences:
// 1. No own 'this' (lexical this)
// 2. No 'arguments' object (use ...rest)
// 3. Cannot be used as constructors
// 4. No prototype property
// 5. Implicit return for single expressions
```

**When to use:**
- Use arrow functions for callbacks, array methods
- Use regular functions for object methods

---

### 9. What is Event Loop?

**Answer:**
```javascript
// JavaScript is single-threaded but can handle async operations

console.log('1');

setTimeout(() => {
  console.log('2');
}, 0);

Promise.resolve().then(() => {
  console.log('3');
});

console.log('4');

// Output: 1, 4, 3, 2

// Execution:
// 1. Call stack executes synchronous code: 1, 4
// 2. Microtask queue (promises): 3
// 3. Macrotask queue (setTimeout): 2
```

**Order:**
1. Call Stack (sync code)
2. Microtask Queue (Promises, queueMicrotask)
3. Macrotask Queue (setTimeout, setInterval, I/O)

---

### 10. Promises

**Answer:**
```javascript
// Object representing eventual completion/failure of async operation

const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve('Success!');
    // or reject('Error!');
  }, 1000);
});

promise
  .then(result => console.log(result))
  .catch(error => console.error(error))
  .finally(() => console.log('Done'));

// States: Pending → Fulfilled OR Rejected

// Chaining
fetch('/api/user')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

---

### 11. Async/Await

**Answer:**
```javascript
// Syntactic sugar over Promises

// With Promises
function getUser() {
  return fetch('/api/user')
    .then(response => response.json())
    .catch(error => console.error(error));
}

// With async/await (cleaner)
async function getUser() {
  try {
    const response = await fetch('/api/user');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
  }
}

// async function always returns a Promise
// await pauses execution until Promise resolves
```

---

### 12. What is the difference between null and undefined?

**Answer:**
```javascript
// undefined: Variable declared but not assigned
let x;
console.log(x); // undefined

// null: Intentional absence of value
let y = null;
console.log(y); // null

typeof undefined; // "undefined"
typeof null;      // "object" (JavaScript bug)

// Comparison
undefined == null;  // true
undefined === null; // false
```

---

### 13. Truthy and Falsy Values

**Answer:**
```javascript
// Falsy values (only 6):
false
0
'' (empty string)
null
undefined
NaN

// Everything else is truthy:
true
1
'hello'
[] (empty array)
{} (empty object)
function() {}

// Usage
if (value) {
  // Runs if value is truthy
}

// Convert to boolean
Boolean(value)
!!value
```

---

### 14. map vs filter vs reduce

**Answer:**
```javascript
const numbers = [1, 2, 3, 4, 5];

// map: Transform each element
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter: Select elements that pass test
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// reduce: Reduce to single value
const sum = numbers.reduce((total, n) => total + n, 0);
// 15

// Chain them
const result = numbers
  .filter(n => n % 2 === 0)  // [2, 4]
  .map(n => n * 2)           // [4, 8]
  .reduce((sum, n) => sum + n, 0); // 12
```

---

### 15. Spread and Rest Operators

**Answer:**
```javascript
// Spread (...): Expands elements

// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const merged = { ...obj1, ...obj2 }; // { a: 1, b: 2, c: 3, d: 4 }

// Rest (...): Collects remaining elements

function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4); // 10

const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first = 1, second = 2, rest = [3, 4, 5]
```

---

### 16. Destructuring

**Answer:**
```javascript
// Array destructuring
const [a, b, c] = [1, 2, 3];
// a = 1, b = 2, c = 3

// Skip elements
const [x, , z] = [1, 2, 3];
// x = 1, z = 3

// Object destructuring
const { name, age } = { name: 'John', age: 30 };
// name = 'John', age = 30

// Rename
const { name: userName } = { name: 'John' };
// userName = 'John'

// Default values
const { city = 'NYC' } = {};
// city = 'NYC'

// Function parameters
function greet({ name, age }) {
  console.log(`${name} is ${age}`);
}
greet({ name: 'John', age: 30 });
```

---

### 17. What is Event Bubbling and Capturing?

**Answer:**
```html
<div id="parent">
  <button id="child">Click</button>
</div>

<script>
// Bubbling (default): child → parent → document
parent.addEventListener('click', () => console.log('Parent'));
child.addEventListener('click', () => console.log('Child'));
// Click button: "Child", then "Parent"

// Capturing: document → parent → child
parent.addEventListener('click', () => console.log('Parent'), true);
child.addEventListener('click', () => console.log('Child'), true);
// Click button: "Parent", then "Child"

// Stop propagation
child.addEventListener('click', (e) => {
  e.stopPropagation();
  console.log('Child');
});
// Click button: Only "Child"
</script>
```

---

### 18. What is Debouncing and Throttling?

**Answer:**
```javascript
// Debouncing: Execute after delay, reset timer on each call
function debounce(func, delay) {
  let timeoutId;
  
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func(...args), delay);
  };
}

// Usage: Search input (wait for user to stop typing)
const handleSearch = debounce((query) => {
  console.log('Searching for:', query);
}, 500);

// Throttling: Execute at most once per interval
function throttle(func, interval) {
  let lastTime = 0;
  
  return function(...args) {
    const now = Date.now();
    
    if (now - lastTime >= interval) {
      lastTime = now;
      func(...args);
    }
  };
}

// Usage: Scroll event (limit execution rate)
const handleScroll = throttle(() => {
  console.log('Scrolled');
}, 1000);
```

---

### 19. What is localStorage vs sessionStorage vs cookies?

**Answer:**
```javascript
// localStorage: Persistent, 5-10MB, never expires
localStorage.setItem('key', 'value');
localStorage.getItem('key');
localStorage.removeItem('key');
localStorage.clear();

// sessionStorage: Tab-specific, 5-10MB, clears on tab close
sessionStorage.setItem('key', 'value');

// Cookies: 4KB, sent with every HTTP request, can set expiration
document.cookie = "username=John; expires=Fri, 31 Dec 2025 23:59:59 GMT; path=/";

// Comparison:
// localStorage: User preferences, cached data
// sessionStorage: Temporary session data
// Cookies: Authentication tokens (httpOnly, secure)
```

---

### 20. What is the difference between shallow copy and deep copy?

**Answer:**
```javascript
const original = {
  name: 'John',
  address: {
    city: 'NYC'
  }
};

// Shallow copy: Copies top level only
const shallow = { ...original };
shallow.address.city = 'LA';
console.log(original.address.city); // 'LA' (mutated!)

// Deep copy: Copies all levels
const deep = JSON.parse(JSON.stringify(original));
deep.address.city = 'Boston';
console.log(original.address.city); // 'NYC' (not mutated)

// Better deep copy (handles functions, dates, etc.)
const deep2 = structuredClone(original); // Modern browsers

// Or use libraries: lodash.cloneDeep()
```

---

## 🎯 Coding Challenges

### Challenge 1: Reverse a String

```javascript
function reverseString(str) {
  return str.split('').reverse().join('');
}

// Or
function reverseString(str) {
  let reversed = '';
  for (let char of str) {
    reversed = char + reversed;
  }
  return reversed;
}
```

### Challenge 2: Check Palindrome

```javascript
function isPalindrome(str) {
  const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  return cleaned === cleaned.split('').reverse().join('');
}
```

### Challenge 3: Find Duplicates

```javascript
function findDuplicates(arr) {
  const seen = new Set();
  const duplicates = new Set();
  
  for (const item of arr) {
    if (seen.has(item)) {
      duplicates.add(item);
    } else {
      seen.add(item);
    }
  }
  
  return Array.from(duplicates);
}
```

### Challenge 4: Flatten Array

```javascript
function flatten(arr) {
  return arr.reduce((flat, item) => {
    return flat.concat(Array.isArray(item) ? flatten(item) : item);
  }, []);
}

// Or use built-in
arr.flat(Infinity);
```

### Challenge 5: Group By Property

```javascript
function groupBy(arr, key) {
  return arr.reduce((result, item) => {
    const group = item[key];
    result[group] = result[group] || [];
    result[group].push(item);
    return result;
  }, {});
}

// Usage
const users = [
  { name: 'John', role: 'admin' },
  { name: 'Jane', role: 'user' },
  { name: 'Bob', role: 'admin' }
];

groupBy(users, 'role');
// { admin: [...], user: [...] }
```

---

## 💡 Quick Tips for Interviews

1. **Explain your thinking**: Talk through your approach
2. **Ask clarifying questions**: Edge cases, constraints
3. **Start simple**: Get basic solution first, then optimize
4. **Test your code**: Walk through with examples
5. **Know time/space complexity**: Big O notation

---

**Next**: [React Interview Questions](./react-questions.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

