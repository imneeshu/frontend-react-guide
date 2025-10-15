# JavaScript Fundamentals

> Master the programming language of the web

[← Back to Roadmap](../learning-roadmap.md)

---

## Table of Contents
1. [Introduction](#introduction)
2. [Variables & Data Types](#variables--data-types)
3. [Operators](#operators)
4. [Control Flow](#control-flow)
5. [Functions](#functions)
6. [Arrays](#arrays)
7. [Objects](#objects)
8. [DOM Manipulation](#dom-manipulation)
9. [Events](#events)
10. [Async JavaScript](#async-javascript)
11. [Interview Questions](#interview-questions)

---

## Introduction

### What is JavaScript?

- **Client-side language**: Runs in the browser
- **Dynamic**: Can change page content without reload
- **Versatile**: Frontend, backend (Node.js), mobile

### How to Run JavaScript

```html
<!-- Inline (not recommended) -->
<button onclick="alert('Hello')">Click</button>

<!-- Internal -->
<script>
    console.log('Hello World');
</script>

<!-- External (best practice) -->
<script src="script.js"></script>
```

### Console Basics

```javascript
console.log('Normal message');
console.error('Error message');
console.warn('Warning message');
console.table([{name: 'John', age: 30}]);
console.clear();
```

---

## Variables & Data Types

### Variables

```javascript
// var (old way - avoid)
var name = 'John';

// let (can be reassigned)
let age = 25;
age = 26; // ✅ Allowed

// const (cannot be reassigned)
const PI = 3.14159;
// PI = 3.14; // ❌ Error

// Best practice:
// Use const by default
// Use let when you need to reassign
// Never use var
```

### Data Types

#### Primitive Types

```javascript
// String
let name = 'John';
let greeting = "Hello";
let template = `Hello ${name}`; // Template literal

// Number
let age = 25;
let price = 19.99;
let negative = -10;

// Boolean
let isActive = true;
let isCompleted = false;

// Undefined
let x;
console.log(x); // undefined

// Null
let empty = null;

// Symbol (ES6)
let id = Symbol('id');

// BigInt (ES2020)
let bigNumber = 9007199254740991n;
```

#### Reference Types

```javascript
// Object
let person = {
    name: 'John',
    age: 30
};

// Array
let numbers = [1, 2, 3, 4, 5];

// Function
function greet() {
    return 'Hello';
}
```

### Type Checking

```javascript
typeof 'Hello'          // "string"
typeof 42               // "number"
typeof true             // "boolean"
typeof undefined        // "undefined"
typeof null             // "object" (JavaScript bug)
typeof {}               // "object"
typeof []               // "object"
typeof function() {}    // "function"

// Better array check
Array.isArray([])       // true
Array.isArray({})       // false
```

### Type Conversion

```javascript
// String to Number
Number('42')           // 42
parseInt('42')         // 42
parseFloat('42.5')     // 42.5
+'42'                  // 42 (unary plus)

// Number to String
String(42)             // "42"
(42).toString()        // "42"
42 + ''                // "42"

// To Boolean
Boolean(1)             // true
Boolean(0)             // false
Boolean('')            // false
Boolean('hello')       // true
!!'hello'              // true (double negation)
```

---

## Operators

### Arithmetic Operators

```javascript
let a = 10, b = 3;

a + b    // 13 (Addition)
a - b    // 7  (Subtraction)
a * b    // 30 (Multiplication)
a / b    // 3.333... (Division)
a % b    // 1  (Remainder/Modulo)
a ** b   // 1000 (Exponentiation)

// Increment/Decrement
let x = 5;
x++      // x = 6 (post-increment)
++x      // x = 7 (pre-increment)
x--      // x = 6 (post-decrement)
--x      // x = 5 (pre-decrement)
```

### Comparison Operators

```javascript
// Equality
5 == '5'     // true (loose equality, type coercion)
5 === '5'    // false (strict equality, no type coercion)
5 != '5'     // false
5 !== '5'    // true

// Always use === and !== (best practice)

// Relational
5 > 3        // true
5 < 3        // false
5 >= 5       // true
5 <= 3       // false
```

### Logical Operators

```javascript
// AND (&&)
true && true     // true
true && false    // false

// OR (||)
true || false    // true
false || false   // false

// NOT (!)
!true            // false
!false           // true

// Short-circuit evaluation
let result = value || 'default';  // If value is falsy, use 'default'
let name = user && user.name;     // Access if user exists

// Nullish coalescing (??) - ES2020
let value = null ?? 'default';    // 'default'
let value2 = 0 ?? 'default';      // 0 (only null/undefined trigger ??)
```

### Assignment Operators

```javascript
let x = 10;

x += 5   // x = x + 5 (15)
x -= 3   // x = x - 3 (12)
x *= 2   // x = x * 2 (24)
x /= 4   // x = x / 4 (6)
x %= 4   // x = x % 4 (2)
```

### Ternary Operator

```javascript
// condition ? valueIfTrue : valueIfFalse
let age = 20;
let status = age >= 18 ? 'Adult' : 'Minor';

// Nested ternary (avoid if too complex)
let grade = score >= 90 ? 'A' : score >= 80 ? 'B' : 'C';
```

---

## Control Flow

### If/Else Statements

```javascript
let age = 18;

if (age >= 18) {
    console.log('Adult');
} else if (age >= 13) {
    console.log('Teenager');
} else {
    console.log('Child');
}

// Truthy and Falsy
// Falsy: false, 0, '', null, undefined, NaN
// Everything else is truthy

if (value) {
    // Runs if value is truthy
}
```

### Switch Statement

```javascript
let day = 'Monday';

switch (day) {
    case 'Monday':
        console.log('Start of work week');
        break;
    case 'Friday':
        console.log('End of work week');
        break;
    case 'Saturday':
    case 'Sunday':
        console.log('Weekend!');
        break;
    default:
        console.log('Midweek');
}
```

### Loops

#### For Loop

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// Loop through array
let fruits = ['apple', 'banana', 'orange'];
for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
```

#### While Loop

```javascript
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

// Do-while (runs at least once)
let j = 0;
do {
    console.log(j);
    j++;
} while (j < 5);
```

#### For...of (Arrays)

```javascript
let fruits = ['apple', 'banana', 'orange'];

for (let fruit of fruits) {
    console.log(fruit);
}
```

#### For...in (Objects)

```javascript
let person = { name: 'John', age: 30, city: 'NYC' };

for (let key in person) {
    console.log(key, person[key]);
}
// name John
// age 30
// city NYC
```

### Break & Continue

```javascript
// Break - exit loop
for (let i = 0; i < 10; i++) {
    if (i === 5) break;
    console.log(i); // 0, 1, 2, 3, 4
}

// Continue - skip iteration
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;
    console.log(i); // 0, 1, 3, 4
}
```

---

## Functions

### Function Declaration

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

console.log(greet('John')); // "Hello, John!"
```

### Function Expression

```javascript
const greet = function(name) {
    return `Hello, ${name}!`;
};

console.log(greet('Jane'));
```

### Arrow Functions (ES6)

```javascript
// Basic syntax
const greet = (name) => {
    return `Hello, ${name}!`;
};

// Shorter (implicit return)
const greet = name => `Hello, ${name}!`;

// Multiple parameters
const add = (a, b) => a + b;

// No parameters
const sayHi = () => 'Hi!';

// Returning object (wrap in parentheses)
const getPerson = () => ({ name: 'John', age: 30 });
```

### Default Parameters

```javascript
function greet(name = 'Guest') {
    return `Hello, ${name}!`;
}

greet();        // "Hello, Guest!"
greet('John');  // "Hello, John!"
```

### Rest Parameters

```javascript
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

sum(1, 2, 3, 4); // 10
```

### Scope

```javascript
// Global scope
let globalVar = 'global';

function outer() {
    // Function scope
    let outerVar = 'outer';
    
    function inner() {
        // Inner function scope
        let innerVar = 'inner';
        console.log(globalVar); // Accessible
        console.log(outerVar);  // Accessible
        console.log(innerVar);  // Accessible
    }
    
    inner();
    // console.log(innerVar); // ❌ Error
}

outer();

// Block scope (let, const)
{
    let blockVar = 'block';
    const blockConst = 'constant';
}
// console.log(blockVar); // ❌ Error
```

### Closures

```javascript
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

// Practical use: Private variables
function createWallet(initialBalance) {
    let balance = initialBalance;
    
    return {
        getBalance: () => balance,
        deposit: (amount) => balance += amount,
        withdraw: (amount) => {
            if (amount <= balance) {
                balance -= amount;
                return amount;
            }
            return 0;
        }
    };
}

const wallet = createWallet(100);
wallet.deposit(50);
console.log(wallet.getBalance()); // 150
```

---

## Arrays

### Creating Arrays

```javascript
let arr1 = [1, 2, 3, 4, 5];
let arr2 = new Array(1, 2, 3);
let arr3 = Array.of(1, 2, 3);
let arr4 = Array.from('hello'); // ['h', 'e', 'l', 'l', 'o']
```

### Array Methods

#### Adding/Removing Elements

```javascript
let fruits = ['apple', 'banana'];

// Add to end
fruits.push('orange');        // ['apple', 'banana', 'orange']

// Remove from end
fruits.pop();                 // ['apple', 'banana']

// Add to beginning
fruits.unshift('mango');      // ['mango', 'apple', 'banana']

// Remove from beginning
fruits.shift();               // ['apple', 'banana']

// Add/remove at index
fruits.splice(1, 0, 'orange'); // Add at index 1
// ['apple', 'orange', 'banana']

fruits.splice(1, 1);           // Remove 1 item at index 1
// ['apple', 'banana']
```

#### Iteration Methods

```javascript
let numbers = [1, 2, 3, 4, 5];

// forEach - iterate
numbers.forEach((num, index) => {
    console.log(num, index);
});

// map - transform array
let doubled = numbers.map(num => num * 2);
// [2, 4, 6, 8, 10]

// filter - filter array
let evens = numbers.filter(num => num % 2 === 0);
// [2, 4]

// find - find first match
let found = numbers.find(num => num > 3);
// 4

// findIndex - find index of first match
let index = numbers.findIndex(num => num > 3);
// 3

// some - check if any match
let hasEven = numbers.some(num => num % 2 === 0);
// true

// every - check if all match
let allPositive = numbers.every(num => num > 0);
// true

// reduce - reduce to single value
let sum = numbers.reduce((total, num) => total + num, 0);
// 15

let product = numbers.reduce((total, num) => total * num, 1);
// 120
```

#### Other Useful Methods

```javascript
let arr = [1, 2, 3, 4, 5];

// slice - copy portion
let sliced = arr.slice(1, 3);   // [2, 3] (doesn't modify original)

// concat - combine arrays
let arr2 = [6, 7, 8];
let combined = arr.concat(arr2); // [1, 2, 3, 4, 5, 6, 7, 8]

// join - array to string
let str = arr.join('-');         // "1-2-3-4-5"

// reverse - reverse array
arr.reverse();                   // [5, 4, 3, 2, 1] (modifies original)

// sort - sort array
let names = ['Charlie', 'Alice', 'Bob'];
names.sort();                    // ['Alice', 'Bob', 'Charlie']

let numbers = [10, 5, 20, 15];
numbers.sort((a, b) => a - b);   // [5, 10, 15, 20]

// includes - check if contains
arr.includes(3);                 // true

// indexOf - find index
arr.indexOf(3);                  // 2 (or -1 if not found)

// flat - flatten nested arrays
let nested = [1, [2, 3], [4, [5, 6]]];
nested.flat();                   // [1, 2, 3, 4, [5, 6]]
nested.flat(2);                  // [1, 2, 3, 4, 5, 6]
```

### Array Destructuring

```javascript
let [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5]

// Skip elements
let [a, , c] = [1, 2, 3];
console.log(a, c);   // 1 3

// Default values
let [x = 0, y = 0] = [1];
console.log(x, y);   // 1 0
```

### Spread Operator

```javascript
let arr1 = [1, 2, 3];
let arr2 = [4, 5, 6];

// Combine arrays
let combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Copy array
let copy = [...arr1]; // [1, 2, 3]

// Pass as arguments
Math.max(...arr1);    // 3
```

---

## Objects

### Creating Objects

```javascript
// Object literal
let person = {
    name: 'John',
    age: 30,
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

// Using new Object()
let person2 = new Object();
person2.name = 'Jane';

// Using Object.create()
let person3 = Object.create(person);
```

### Accessing Properties

```javascript
let person = {
    name: 'John',
    age: 30,
    'full-name': 'John Doe'
};

// Dot notation
console.log(person.name);

// Bracket notation
console.log(person['age']);
console.log(person['full-name']); // Required for special characters

// Dynamic access
let prop = 'name';
console.log(person[prop]);
```

### Methods Shorthand (ES6)

```javascript
let person = {
    name: 'John',
    
    // Old way
    greet: function() {
        return `Hello, I'm ${this.name}`;
    },
    
    // ES6 shorthand
    sayHi() {
        return `Hi, I'm ${this.name}`;
    }
};
```

### Object Methods

```javascript
let person = {
    name: 'John',
    age: 30,
    city: 'NYC'
};

// Get keys
Object.keys(person);
// ['name', 'age', 'city']

// Get values
Object.values(person);
// ['John', 30, 'NYC']

// Get entries (key-value pairs)
Object.entries(person);
// [['name', 'John'], ['age', 30], ['city', 'NYC']]

// Assign (merge objects)
let address = { city: 'LA', country: 'USA' };
let merged = Object.assign({}, person, address);

// Spread operator (modern way)
let merged2 = { ...person, ...address };

// Freeze (prevent modifications)
Object.freeze(person);

// Seal (prevent adding/removing properties)
Object.seal(person);
```

### Object Destructuring

```javascript
let person = {
    name: 'John',
    age: 30,
    city: 'NYC'
};

// Basic destructuring
let { name, age } = person;
console.log(name, age); // 'John' 30

// Rename variables
let { name: personName } = person;
console.log(personName); // 'John'

// Default values
let { country = 'USA' } = person;
console.log(country); // 'USA'

// Rest operator
let { name, ...rest } = person;
console.log(rest); // { age: 30, city: 'NYC' }

// Nested destructuring
let user = {
    id: 1,
    profile: {
        name: 'John',
        age: 30
    }
};

let { profile: { name, age } } = user;
console.log(name, age); // 'John' 30
```

### This Keyword

```javascript
let person = {
    name: 'John',
    greet: function() {
        console.log(this.name); // 'John'
    },
    
    // Arrow functions don't have their own 'this'
    greetArrow: () => {
        console.log(this.name); // undefined (or global)
    }
};

person.greet();
```

---

## DOM Manipulation

### Selecting Elements

```javascript
// By ID
let element = document.getElementById('myId');

// By class name
let elements = document.getElementsByClassName('myClass');

// By tag name
let paragraphs = document.getElementsByTagName('p');

// Query selector (CSS selector)
let element = document.querySelector('.myClass');
let elements = document.querySelectorAll('.myClass');

// Modern preference: querySelector/querySelectorAll
```

### Modifying Content

```javascript
let element = document.querySelector('#myElement');

// Text content (safer, no HTML)
element.textContent = 'New text';

// HTML content
element.innerHTML = '<strong>Bold text</strong>';

// Input value
let input = document.querySelector('input');
input.value = 'New value';
```

### Modifying Attributes

```javascript
let img = document.querySelector('img');

// Get attribute
img.getAttribute('src');

// Set attribute
img.setAttribute('src', 'new-image.jpg');

// Remove attribute
img.removeAttribute('alt');

// Direct property access
img.src = 'image.jpg';
img.alt = 'Description';
```

### Modifying Styles

```javascript
let element = document.querySelector('#myElement');

// Inline styles
element.style.color = 'red';
element.style.backgroundColor = 'blue';
element.style.fontSize = '20px';

// Add/remove classes (preferred)
element.classList.add('active');
element.classList.remove('hidden');
element.classList.toggle('dark-mode');
element.classList.contains('active'); // true/false
```

### Creating and Removing Elements

```javascript
// Create element
let div = document.createElement('div');
div.textContent = 'Hello';
div.classList.add('myClass');

// Append to parent
document.body.appendChild(div);

// Insert before
let parent = document.querySelector('#parent');
let child = document.querySelector('#child');
parent.insertBefore(div, child);

// Modern: append, prepend, before, after
parent.append(div);          // Add at end
parent.prepend(div);         // Add at beginning
child.before(div);           // Insert before child
child.after(div);            // Insert after child

// Remove element
div.remove();

// Remove child
parent.removeChild(child);
```

### Traversing DOM

```javascript
let element = document.querySelector('#myElement');

// Parent
element.parentElement;
element.parentNode;

// Children
element.children;            // HTML collection
element.firstElementChild;
element.lastElementChild;
element.childElementCount;

// Siblings
element.nextElementSibling;
element.previousElementSibling;

// Find closest ancestor
element.closest('.container');
```

---

## Events

### Adding Event Listeners

```javascript
let button = document.querySelector('#myButton');

// Method 1: addEventListener (preferred)
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
});

// Arrow function
button.addEventListener('click', (event) => {
    console.log('Clicked!', event);
});

// Named function (easier to remove)
function handleClick(event) {
    console.log('Clicked!');
}
button.addEventListener('click', handleClick);

// Remove event listener
button.removeEventListener('click', handleClick);
```

### Common Events

```javascript
// Mouse events
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('mouseenter', handler);
element.addEventListener('mouseleave', handler);
element.addEventListener('mousemove', handler);

// Keyboard events
document.addEventListener('keydown', (e) => {
    console.log(e.key);
});
document.addEventListener('keyup', handler);
document.addEventListener('keypress', handler);

// Form events
input.addEventListener('input', handler);   // On every change
input.addEventListener('change', handler);  // On blur after change
form.addEventListener('submit', (e) => {
    e.preventDefault(); // Prevent form submission
    // Handle form data
});

// Window events
window.addEventListener('load', handler);
window.addEventListener('resize', handler);
window.addEventListener('scroll', handler);

// Focus events
input.addEventListener('focus', handler);
input.addEventListener('blur', handler);
```

### Event Object

```javascript
button.addEventListener('click', function(event) {
    // Target element
    console.log(event.target);
    
    // Event type
    console.log(event.type); // 'click'
    
    // Prevent default
    event.preventDefault();
    
    // Stop propagation
    event.stopPropagation();
    
    // Mouse position
    console.log(event.clientX, event.clientY);
    
    // Keyboard key
    console.log(event.key);
    console.log(event.code);
});
```

### Event Delegation

```javascript
// Instead of adding listener to each item
document.querySelector('#list').addEventListener('click', function(e) {
    if (e.target.matches('.list-item')) {
        console.log('List item clicked:', e.target.textContent);
    }
});

// Benefits: Works for dynamically added elements
```

---

## Async JavaScript

### Callbacks

```javascript
function fetchData(callback) {
    setTimeout(() => {
        callback('Data received');
    }, 1000);
}

fetchData((data) => {
    console.log(data);
});

// Callback hell (avoid)
doSomething((result1) => {
    doSomethingElse(result1, (result2) => {
        doAnotherThing(result2, (result3) => {
            // Nested callbacks...
        });
    });
});
```

### Promises

```javascript
// Creating a Promise
let promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        let success = true;
        if (success) {
            resolve('Success!');
        } else {
            reject('Error!');
        }
    }, 1000);
});

// Consuming a Promise
promise
    .then(result => {
        console.log(result);
        return 'Next step';
    })
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.error(error);
    })
    .finally(() => {
        console.log('Cleanup');
    });

// Chaining Promises
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

### Async/Await

```javascript
// Async function returns a Promise
async function fetchData() {
    try {
        let response = await fetch('https://api.example.com/data');
        let data = await response.json();
        return data;
    } catch (error) {
        console.error('Error:', error);
    }
}

// Call async function
fetchData().then(data => console.log(data));

// Or in another async function
async function main() {
    let data = await fetchData();
    console.log(data);
}
```

### Fetch API

```javascript
// GET request
fetch('https://api.example.com/users')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// POST request
fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        name: 'John',
        email: 'john@example.com'
    })
})
    .then(response => response.json())
    .then(data => console.log(data));

// With async/await
async function getUsers() {
    try {
        const response = await fetch('https://api.example.com/users');
        if (!response.ok) {
            throw new Error('Network response was not ok');
        }
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Fetch error:', error);
    }
}
```

### Promise.all & Promise.race

```javascript
// Promise.all - wait for all
let promise1 = fetch('/api/users');
let promise2 = fetch('/api/posts');

Promise.all([promise1, promise2])
    .then(([users, posts]) => {
        console.log(users, posts);
    });

// Promise.race - first to complete
Promise.race([promise1, promise2])
    .then(result => {
        console.log('First result:', result);
    });

// Promise.allSettled - all results (success or failure)
Promise.allSettled([promise1, promise2])
    .then(results => {
        results.forEach(result => {
            if (result.status === 'fulfilled') {
                console.log(result.value);
            } else {
                console.error(result.reason);
            }
        });
    });
```

---

## Interview Questions

### Basic Questions

**Q1: What is JavaScript?**
```
JavaScript is a high-level, interpreted programming language used to:
- Make web pages interactive
- Build web, mobile, and desktop applications
- Create server-side applications (Node.js)

Features: Dynamic typing, first-class functions, prototype-based OOP
```

**Q2: Difference between var, let, and const?**
```
var:
- Function-scoped
- Can be redeclared
- Hoisted (initialized as undefined)
- Avoid using

let:
- Block-scoped
- Cannot be redeclared
- Not initialized until declaration
- Use for reassignable variables

const:
- Block-scoped
- Cannot be reassigned
- Must be initialized
- Use by default (prefer immutability)
```

**Q3: What is hoisting?**
```javascript
// Variables declared with var are "hoisted" to the top
console.log(x); // undefined (not error)
var x = 5;

// Equivalent to:
var x;
console.log(x);
x = 5;

// Functions are also hoisted
greet(); // Works!
function greet() {
    console.log('Hello');
}

// let/const are hoisted but in "temporal dead zone"
console.log(y); // ReferenceError
let y = 5;
```

**Q4: Explain == vs ===**
```javascript
// == (loose equality) - type coercion
5 == '5'        // true
0 == false      // true
null == undefined // true

// === (strict equality) - no type coercion
5 === '5'       // false
0 === false     // false
null === undefined // false

// Always use === and !== (best practice)
```

**Q5: What are truthy and falsy values?**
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
[]
{}
function() {}

// Usage
if (value) {
    // Runs if value is truthy
}
```

**Q6: What is the difference between null and undefined?**
```
undefined:
- Variable declared but not assigned
- Function with no return statement
- Missing object property

null:
- Intentional absence of value
- Must be explicitly assigned

typeof undefined // "undefined"
typeof null      // "object" (JavaScript bug)
```

**Q7: Explain scope in JavaScript**
```javascript
// Global scope
let globalVar = 'global';

function outer() {
    // Function scope
    let outerVar = 'outer';
    
    if (true) {
        // Block scope (let, const)
        let blockVar = 'block';
        var funcVar = 'function'; // var is function-scoped
    }
    
    console.log(blockVar); // Error
    console.log(funcVar);  // Works
}

// Scope chain: inner → outer → global
```

**Q8: What is a closure?**
```javascript
function outer() {
    let count = 0;
    
    return function inner() {
        count++;
        return count;
    };
}

const counter = outer();
counter(); // 1
counter(); // 2

// Inner function "closes over" outer function's variables
// Even after outer() has executed
```

**Q9: What is 'this' keyword?**
```javascript
// 'this' refers to the object calling the function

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
        console.log(this.name); // undefined (or window.name)
    }
};
```

**Q10: Explain event bubbling and capturing**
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

### Advanced Questions

**Q11: What is the difference between map, filter, and reduce?**
```javascript
let numbers = [1, 2, 3, 4, 5];

// map: Transform each element
let doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter: Filter elements
let evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// reduce: Reduce to single value
let sum = numbers.reduce((total, n) => total + n, 0);
// 15

// Chain them
let result = numbers
    .filter(n => n % 2 === 0)
    .map(n => n * 2)
    .reduce((total, n) => total + n, 0);
// 12 (2*2 + 4*2)
```

**Q12: Explain promises**
```javascript
// Promise has 3 states:
// 1. Pending
// 2. Fulfilled (resolved)
// 3. Rejected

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
```

**Q13: What is async/await?**
```javascript
// Syntactic sugar over Promises
// Makes asynchronous code look synchronous

async function fetchUser() {
    try {
        const response = await fetch('/api/user');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error(error);
    }
}

// vs Promise version
function fetchUser() {
    return fetch('/api/user')
        .then(response => response.json())
        .catch(error => console.error(error));
}
```

**Q14: What is destructuring?**
```javascript
// Array destructuring
const [a, b, ...rest] = [1, 2, 3, 4, 5];
// a = 1, b = 2, rest = [3, 4, 5]

// Object destructuring
const { name, age } = { name: 'John', age: 30 };
// name = 'John', age = 30

// Function parameters
function greet({ name, age }) {
    console.log(`${name} is ${age}`);
}
greet({ name: 'John', age: 30 });

// Default values
const { name = 'Guest' } = {};
// name = 'Guest'
```

**Q15: What is the spread operator?**
```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]
const copy = [...arr1]; // [1, 2, 3]

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const merged = { ...obj1, ...obj2 }; // { a: 1, b: 2, c: 3, d: 4 }

// Function arguments
Math.max(...arr1); // 3
```

---

## Practice Exercises

### Exercise 1: Array Manipulation
Create functions to:
- Remove duplicates from array
- Find max/min without Math.max/min
- Flatten nested array
- Group array items by property

### Exercise 2: DOM To-Do List
Build a to-do list with:
- Add task
- Mark complete
- Delete task
- Filter (all/active/completed)
- Store in localStorage

### Exercise 3: API Integration
Fetch data from public API:
- Display loading state
- Handle errors
- Display data in cards
- Add search/filter

### Exercise 4: Calculator
Build a calculator that:
- Performs basic operations
- Handles decimal numbers
- Has clear function
- Prevents invalid operations

---

## Resources

- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [JavaScript.info](https://javascript.info/)
- [Eloquent JavaScript](https://eloquentjavascript.net/)
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)

---

**Next Step**: [ES6+ Modern JavaScript](./es6-plus.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

