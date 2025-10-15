# ES6+ Modern JavaScript

> Master modern JavaScript features essential for React

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [Arrow Functions](#arrow-functions)
2. [Template Literals](#template-literals)
3. [Destructuring](#destructuring)
4. [Spread & Rest](#spread--rest)
5. [Enhanced Object Literals](#enhanced-object-literals)
6. [Classes](#classes)
7. [Modules](#modules)
8. [Promises & Async/Await](#promises--asyncawait)
9. [New Array & Object Methods](#new-array--object-methods)
10. [Optional Chaining & Nullish Coalescing](#optional-chaining--nullish-coalescing)
11. [Interview Questions](#interview-questions)

---

## Arrow Functions

### Syntax

```javascript
// Traditional function
function add(a, b) {
    return a + b;
}

// Arrow function
const add = (a, b) => {
    return a + b;
};

// Implicit return (one-liner)
const add = (a, b) => a + b;

// Single parameter (no parentheses needed)
const double = n => n * 2;

// No parameters
const sayHi = () => 'Hello!';

// Returning object (wrap in parentheses)
const makePerson = (name, age) => ({ name, age });
```

### Key Differences from Regular Functions

```javascript
// 1. No 'this' binding
const obj = {
    name: 'John',
    
    // Regular function - has own 'this'
    regularFunc: function() {
        console.log(this.name); // 'John'
    },
    
    // Arrow function - inherits 'this' from parent scope
    arrowFunc: () => {
        console.log(this.name); // undefined (or global)
    }
};

// 2. Cannot be used as constructors
const Person = (name) => {
    this.name = name; // ❌ Error
};
// new Person('John'); // TypeError

// 3. No 'arguments' object
function regular() {
    console.log(arguments); // Works
}

const arrow = () => {
    console.log(arguments); // ❌ ReferenceError
    // Use rest parameters instead: (...args)
};
```

### When to Use Arrow Functions

```javascript
// ✅ Good uses:
// Callbacks
[1, 2, 3].map(n => n * 2);

setTimeout(() => {
    console.log('Hello');
}, 1000);

// ❌ Avoid:
// Object methods (need 'this')
const obj = {
    name: 'John',
    greet: () => console.log(this.name) // Won't work
};

// Event handlers (when you need 'this' to be the element)
button.addEventListener('click', () => {
    console.log(this); // Not the button
});
```

---

## Template Literals

### Basic Usage

```javascript
// Old way
const name = 'John';
const age = 30;
const message = 'Hello, my name is ' + name + ' and I am ' + age + ' years old.';

// Template literals
const message = `Hello, my name is ${name} and I am ${age} years old.`;

// Expressions
const total = `Total: ${5 + 10}`; // "Total: 15"
const status = `You are ${age >= 18 ? 'adult' : 'minor'}`;
```

### Multi-line Strings

```javascript
// Old way
const html = '<div>\n' +
             '  <h1>Title</h1>\n' +
             '</div>';

// Template literals
const html = `
  <div>
    <h1>Title</h1>
  </div>
`;
```

### Tagged Templates (Advanced)

```javascript
function highlight(strings, ...values) {
    return strings.reduce((result, string, i) => {
        return `${result}${string}<strong>${values[i] || ''}</strong>`;
    }, '');
}

const name = 'John';
const age = 30;
const message = highlight`Name: ${name}, Age: ${age}`;
// "Name: <strong>John</strong>, Age: <strong>30</strong>"
```

---

## Destructuring

### Array Destructuring

```javascript
const numbers = [1, 2, 3, 4, 5];

// Basic
const [first, second] = numbers;
// first = 1, second = 2

// Skip elements
const [a, , c] = numbers;
// a = 1, c = 3

// Rest operator
const [head, ...tail] = numbers;
// head = 1, tail = [2, 3, 4, 5]

// Default values
const [x = 0, y = 0] = [1];
// x = 1, y = 0

// Swapping variables
let a = 1, b = 2;
[a, b] = [b, a];
// a = 2, b = 1

// Nested arrays
const nested = [1, [2, 3], 4];
const [one, [two, three], four] = nested;
```

### Object Destructuring

```javascript
const person = {
    name: 'John',
    age: 30,
    city: 'NYC',
    country: 'USA'
};

// Basic
const { name, age } = person;

// Rename variables
const { name: personName, age: personAge } = person;
// personName = 'John'

// Default values
const { country, state = 'Unknown' } = person;
// state = 'Unknown'

// Rest operator
const { name, ...rest } = person;
// rest = { age: 30, city: 'NYC', country: 'USA' }

// Nested objects
const user = {
    id: 1,
    profile: {
        name: 'John',
        email: 'john@example.com'
    }
};

const { profile: { name, email } } = user;
// name = 'John', email = 'john@example.com'

// Or keep profile
const { profile } = user;
```

### Function Parameters

```javascript
// Object destructuring in parameters
function greet({ name, age = 0 }) {
    console.log(`${name} is ${age} years old`);
}

greet({ name: 'John', age: 30 });

// Array destructuring in parameters
function sum([a, b]) {
    return a + b;
}

sum([5, 10]); // 15

// Real-world example: React props
function UserCard({ name, email, avatar = 'default.jpg' }) {
    return `<div>${name} - ${email}</div>`;
}
```

---

## Spread & Rest

### Spread Operator (...)

```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// Combine arrays
const combined = [...arr1, ...arr2];
// [1, 2, 3, 4, 5, 6]

const with Zero = [0, ...arr1];
// [0, 1, 2, 3]

// Copy array (shallow)
const copy = [...arr1];

// Pass as function arguments
const numbers = [1, 5, 3, 9, 2];
Math.max(...numbers); // 9

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };

// Merge objects
const merged = { ...obj1, ...obj2 };
// { a: 1, b: 2, c: 3, d: 4 }

// Override properties
const updated = { ...obj1, b: 99 };
// { a: 1, b: 99 }

// Copy object (shallow)
const objCopy = { ...obj1 };

// Add new properties
const extended = { ...obj1, e: 5 };
```

### Rest Parameters

```javascript
// Collect remaining arguments
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3, 4, 5); // 15

// Mix with regular parameters
function multiply(multiplier, ...numbers) {
    return numbers.map(n => n * multiplier);
}

multiply(2, 1, 2, 3); // [2, 4, 6]

// Object rest
const person = { name: 'John', age: 30, city: 'NYC', country: 'USA' };
const { name, ...details } = person;
// details = { age: 30, city: 'NYC', country: 'USA' }
```

---

## Enhanced Object Literals

### Property Shorthand

```javascript
const name = 'John';
const age = 30;

// Old way
const person = {
    name: name,
    age: age
};

// Shorthand
const person = { name, age };
```

### Method Shorthand

```javascript
// Old way
const obj = {
    sayHi: function() {
        return 'Hi!';
    }
};

// Shorthand
const obj = {
    sayHi() {
        return 'Hi!';
    }
};
```

### Computed Property Names

```javascript
const key = 'name';
const value = 'John';

// Old way
const obj = {};
obj[key] = value;

// ES6
const obj = {
    [key]: value,
    ['age']: 30,
    [`${key}Count`]: 1
};
// { name: 'John', age: 30, nameCount: 1 }
```

---

## Classes

### Basic Class

```javascript
class Person {
    // Constructor
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    // Method
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    // Getter
    get info() {
        return `${this.name} (${this.age})`;
    }
    
    // Setter
    set age(value) {
        if (value < 0) throw new Error('Invalid age');
        this._age = value;
    }
    
    // Static method
    static create(name, age) {
        return new Person(name, age);
    }
}

// Usage
const john = new Person('John', 30);
john.greet(); // "Hello, I'm John"
Person.create('Jane', 25);
```

### Inheritance

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        return `${this.name} makes a sound`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name); // Call parent constructor
        this.breed = breed;
    }
    
    // Override method
    speak() {
        return `${this.name} barks`;
    }
    
    // Call parent method
    describe() {
        return `${super.speak()} - ${this.breed}`;
    }
}

const dog = new Dog('Buddy', 'Golden Retriever');
dog.speak(); // "Buddy barks"
```

### Private Fields (ES2022)

```javascript
class BankAccount {
    #balance = 0; // Private field
    
    deposit(amount) {
        this.#balance += amount;
    }
    
    getBalance() {
        return this.#balance;
    }
}

const account = new BankAccount();
account.deposit(100);
console.log(account.getBalance()); // 100
// console.log(account.#balance); // ❌ SyntaxError
```

---

## Modules

### Named Exports

```javascript
// math.js
export const PI = 3.14159;

export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

// Or export at end
const multiply = (a, b) => a * b;
const divide = (a, b) => a / b;
export { multiply, divide };
```

### Named Imports

```javascript
// Import specific exports
import { add, subtract } from './math.js';

// Rename imports
import { add as sum } from './math.js';

// Import all as namespace
import * as math from './math.js';
math.add(5, 3);
```

### Default Export

```javascript
// person.js
export default class Person {
    constructor(name) {
        this.name = name;
    }
}

// Or
class Person { }
export default Person;

// Or
export default function() { }
```

### Default Import

```javascript
// Can use any name
import Person from './person.js';
import MyPerson from './person.js';

// Mix default and named
import Person, { age, city } from './person.js';
```

### Dynamic Imports

```javascript
// Load module conditionally
if (condition) {
    import('./module.js').then(module => {
        module.doSomething();
    });
}

// With async/await
async function loadModule() {
    const module = await import('./module.js');
    module.doSomething();
}
```

---

## Promises & Async/Await

### Creating Promises

```javascript
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve('Success!');
        } else {
            reject('Error!');
        }
    }, 1000);
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error))
    .finally(() => console.log('Cleanup'));
```

### Promise Chaining

```javascript
fetch('/api/user')
    .then(response => response.json())
    .then(user => fetch(`/api/posts/${user.id}`))
    .then(response => response.json())
    .then(posts => console.log(posts))
    .catch(error => console.error(error));
```

### Async/Await

```javascript
async function fetchUser() {
    try {
        const response = await fetch('/api/user');
        const user = await response.json();
        return user;
    } catch (error) {
        console.error('Error:', error);
    }
}

// Sequential
async function sequential() {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    return { user, posts };
}

// Parallel
async function parallel() {
    const [user, posts] = await Promise.all([
        fetchUser(),
        fetchPosts()
    ]);
    return { user, posts };
}
```

### Promise Static Methods

```javascript
// Promise.all - wait for all (fails if one fails)
Promise.all([promise1, promise2, promise3])
    .then(([result1, result2, result3]) => {
        console.log(result1, result2, result3);
    });

// Promise.race - first to complete
Promise.race([promise1, promise2])
    .then(result => console.log('First:', result));

// Promise.allSettled - all results (ES2020)
Promise.allSettled([promise1, promise2])
    .then(results => {
        results.forEach(result => {
            if (result.status === 'fulfilled') {
                console.log('Success:', result.value);
            } else {
                console.log('Error:', result.reason);
            }
        });
    });

// Promise.any - first to succeed (ES2021)
Promise.any([promise1, promise2])
    .then(result => console.log('First success:', result))
    .catch(() => console.log('All failed'));
```

---

## New Array & Object Methods

### Array Methods

```javascript
const numbers = [1, 2, 3, 4, 5];

// find - first element matching condition
numbers.find(n => n > 3); // 4

// findIndex - index of first match
numbers.findIndex(n => n > 3); // 3

// findLast - last element matching (ES2023)
numbers.findLast(n => n > 3); // 5

// includes - check if contains
numbers.includes(3); // true

// flat - flatten nested arrays
[1, [2, [3, [4]]]].flat(); // [1, 2, [3, [4]]]
[1, [2, [3, [4]]]].flat(2); // [1, 2, 3, [4]]
[1, [2, [3, [4]]]].flat(Infinity); // [1, 2, 3, 4]

// flatMap - map then flat
[1, 2, 3].flatMap(n => [n, n * 2]);
// [1, 2, 2, 4, 3, 6]

// at - get element by index (negative supported) (ES2022)
numbers.at(0);   // 1
numbers.at(-1);  // 5
numbers.at(-2);  // 4
```

### Object Methods

```javascript
const obj = { a: 1, b: 2, c: 3 };

// Object.keys
Object.keys(obj); // ['a', 'b', 'c']

// Object.values
Object.values(obj); // [1, 2, 3]

// Object.entries
Object.entries(obj); // [['a', 1], ['b', 2], ['c', 3]]

// Object.fromEntries (inverse of entries)
Object.fromEntries([['a', 1], ['b', 2]]); // { a: 1, b: 2 }

// Object.assign - merge objects
Object.assign({}, obj, { d: 4 });

// Object.freeze - prevent modifications
Object.freeze(obj);

// Object.seal - prevent add/remove properties
Object.seal(obj);

// Object.hasOwnProperty
obj.hasOwnProperty('a'); // true
```

---

## Optional Chaining & Nullish Coalescing

### Optional Chaining (?.)

```javascript
const user = {
    name: 'John',
    address: {
        city: 'NYC'
    }
};

// Old way
const city = user && user.address && user.address.city;

// Optional chaining
const city = user?.address?.city; // 'NYC'

// If property doesn't exist
const country = user?.address?.country; // undefined (no error)

// Optional function call
const result = obj.method?.();

// Optional array access
const first = arr?.[0];

// Real-world example
const streetName = user?.address?.street?.name ?? 'Unknown';
```

### Nullish Coalescing (??)

```javascript
// Old way - uses || (problem with falsy values)
const value = userInput || 'default';
// If userInput is 0 or '', it uses 'default' ❌

// Nullish coalescing - only null/undefined
const value = userInput ?? 'default';
// If userInput is 0 or '', it uses 0 or '' ✅

// Examples
0 ?? 'default';        // 0
'' ?? 'default';       // ''
false ?? 'default';    // false
null ?? 'default';     // 'default'
undefined ?? 'default'; // 'default'

// Combined with optional chaining
const port = config?.server?.port ?? 3000;
```

### Logical Assignment Operators (ES2021)

```javascript
// ||= - assign if falsy
let a = 0;
a ||= 10; // a = 10

// &&= - assign if truthy
let b = 5;
b &&= 10; // b = 10

// ??= - assign if nullish
let c = null;
c ??= 10; // c = 10

let d = 0;
d ??= 10; // d = 0 (not nullish)
```

---

## Interview Questions

**Q1: What are arrow functions? How are they different?**
```javascript
// Differences:
// 1. Lexical 'this' (inherits from parent scope)
const obj = {
    name: 'John',
    regular: function() {
        console.log(this.name); // 'John'
    },
    arrow: () => {
        console.log(this.name); // undefined
    }
};

// 2. No 'arguments' object
// 3. Cannot be used as constructors
// 4. More concise syntax
```

**Q2: Explain template literals**
```javascript
const name = 'John';
const age = 30;

// Multi-line strings
const message = `
    Hello ${name},
    You are ${age} years old.
`;

// Expressions
const status = `Status: ${age >= 18 ? 'Adult' : 'Minor'}`;
```

**Q3: What is destructuring?**
```javascript
// Extract values from arrays/objects

// Array
const [a, b, ...rest] = [1, 2, 3, 4];

// Object
const { name, age } = { name: 'John', age: 30 };

// Function parameters
function greet({ name, age = 0 }) {
    console.log(`${name} is ${age}`);
}
```

**Q4: Explain spread operator**
```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];

// Objects
const obj1 = { a: 1 };
const obj2 = { b: 2 };
const merged = { ...obj1, ...obj2 };

// Function arguments
Math.max(...arr1);
```

**Q5: What are Promises?**
```javascript
// Object representing eventual completion/failure of async operation

const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve('Success!');
    }, 1000);
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

**Q6: Async/await vs Promises?**
```javascript
// Promises
fetch('/api/user')
    .then(response => response.json())
    .then(user => console.log(user))
    .catch(error => console.error(error));

// Async/await (cleaner)
async function getUser() {
    try {
        const response = await fetch('/api/user');
        const user = await response.json();
        console.log(user);
    } catch (error) {
        console.error(error);
    }
}
```

**Q7: What is optional chaining?**
```javascript
// Safely access nested properties
const city = user?.address?.city;

// Instead of:
const city = user && user.address && user.address.city;

// Prevents errors when property doesn't exist
```

**Q8: Nullish coalescing vs OR operator?**
```javascript
// || (OR) - uses right side if left is falsy
0 || 10;    // 10
'' || 'hi'; // 'hi'

// ?? (nullish) - only null/undefined
0 ?? 10;    // 0
'' ?? 'hi'; // ''
null ?? 10; // 10
```

**Q9: What are ES6 modules?**
```javascript
// Export
export const name = 'John';
export function greet() { }
export default class Person { }

// Import
import Person, { name, greet } from './module.js';

// Benefits: Encapsulation, reusability, maintainability
```

**Q10: Explain Promise.all vs Promise.race**
```javascript
// Promise.all - wait for all (parallel execution)
Promise.all([fetch1, fetch2, fetch3])
    .then(([res1, res2, res3]) => {
        // All completed
    });
// Fails if any promise rejects

// Promise.race - first to complete wins
Promise.race([fetch1, fetch2])
    .then(result => {
        // First one done
    });
```

---

## Practice Exercises

### Exercise 1: Refactor to ES6
Convert old JavaScript code to use:
- Arrow functions
- Template literals
- Destructuring
- Spread operator
- Classes

### Exercise 2: Async Operations
Build a function that:
- Fetches data from multiple APIs
- Uses async/await
- Handles errors properly
- Returns combined results

### Exercise 3: Module System
Create a utility library with:
- Multiple named exports
- One default export
- Use in another file

### Exercise 4: Advanced Array Operations
Use modern array methods to:
- Transform data
- Filter based on conditions
- Group items
- Calculate statistics

---

## Resources

- [ES6 Features](http://es6-features.org/)
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [JavaScript.info](https://javascript.info/)
- [Can I Use](https://caniuse.com/) - Browser compatibility

---

**Next Step**: [React Introduction](../02-react-basics/introduction.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

