## A1 Difference Between var, let, and const in JavaScript.

1. Scope
var :
 Function scoped.
 If declared inside a function, it can only be used inside that function.
 Ignores block scope (if, for, while).
 Example:
 if (true) {
    var name = "Ali";
}
console.log(name); // Ali

let :
 Block scoped.
 Only accessible inside the block where it is declared.
 Example:
 if (true) {
    let age = 20;
}
console.log(age); // Error

const :
 Also block scoped.
Example:
if (true) {
    const city = "Lahore";
}
console.log(city); // Error

2. Hoisting
All three are hoisted, but they behave differently.
var :
console.log(a);
var a = 10;
Output:
undefined
## Reason:
JavaScript internally treats it like:
var a;
console.log(a);
a = 10;
let :
console.log(b);
let b = 20;
output:
ReferenceError
const :
console.log(c);
const c = 30;
Output:
ReferenceError
var is hoisted and initialized with undefined, while let and const are hoisted but remain inaccessible before declaration.
3. Temporal Dead Zone (TDZ)
What is TDZ?
The period between entering a scope and declaring a let or const variable.
Example:
{
    console.log(x); // Error
    let x = 5;
}
The area before let x = 5 is called the Temporal Dead Zone.

Same for const:
{
    console.log(y); // Error
    const y = 10;
}
## Does var have TDZ?
 No
## Do let and const have TDZ?
 Yes
4. Re-declaration and Re-assignment.
Feature	     var	let	   const
Re-declare	 Yes	 No	    No
Re-assign	 Yes	 Yes    No
var:
var a = 10;
var a = 20; // Allowed

a = 30; // Allowed
let:
let b = 10;

// let b = 20; // Error

b = 30; // Allowed
const:
const c = 10;

// const c = 20; // Error

c = 30; // Error
Important const Interview Question
const person = {
    name: "Ali"
};

person.name = "Ahmed";

Is this allowed?
Yes
Because const prevents changing the reference, not the object's contents.

person.name = "Ahmed"; // Allowed
But:

person = {};

 Error
5. Which One Should Be Used in Modern JavaScript?
Recommended Practice
Use:
const by default
const pi = 3.14;
Because it prevents accidental reassignment.
Use let when value will change.
let count = 0;
count++;
Avoid var
Reason:

Function-scoped
Can be redeclared
Causes bugs due to hoisting behavior

Modern JavaScript mostly uses let and const.
Interview Answer (5 Marks)

var, let, and const are used to declare variables in JavaScript. var is function-scoped, while let and const are block-scoped. All three are hoisted, but var is initialized with undefined, whereas let and const remain in the Temporal Dead Zone (TDZ) until their declaration is reached. var allows both re-declaration and re-assignment, let allows only re-assignment, and const allows neither. In modern JavaScript, const is preferred by default, let is used when a value needs to change, and var is generally avoided because of its confusing scope and hoisting behavior.

## A2 What is the V8 Engine? What does it mean that JavaScript is Single-Threaded?
1. What is the V8 Engine?

V8 is Google's open-source JavaScript engine.

It is responsible for:

Reading JavaScript code
Converting it into machine code
Executing the code efficiently

V8 was developed for:

Google Chrome

and is also used by:

Node.js
Simple Example:
let x = 10;
let y = 20;
console.log(x + y);
The browser cannot understand JavaScript directly.

V8:

Parses the code
Compiles it
Executes it as machine code
2. What is JIT (Just-In-Time) Compilation?

Older engines used interpreters only.

V8 uses JIT Compilation.
JS Code
   ↓
Interpret line by line
V8 does:
JS Code
   ↓
Compile to Machine Code
   ↓
Execute Faster
Why is it useful?
Faster execution
Better performance
Optimizes frequently used code
3. What does Single-Threaded mean?

JavaScript has:

One Call Stack
One main thread

Only one task can execute at a time.

Example:console.log("A");
console.log("B");
console.log("C");
Execution:
Call Stack

A
B
C
Output:
A
B
C
Each statement waits for the previous one to finish.

Call Stack

The Call Stack keeps track of function execution.
function first() {
    second();
}

function second() {
    console.log("Hello");
}

first();
Stack execution:
second()
first()
Global()
After execution:

Global()
4. If JavaScript is Single-Threaded, how does setTimeout work?

This is where many interview questions begin.

Example:
console.log("Start");

setTimeout(() => {
    console.log("Timer");
}, 2000);

console.log("End");
Output:
Start
End
Timer
Many beginners expect:

Start
Timer
End
But that's wrong.

5. Runtime Components
Call Stack

Executes JavaScript code.

Call Stack

Only one thing runs here at a time.

Web APIs

Provided by the browser.

Examples:
setTimeout
fetch
DOM Events

When JavaScript encounters:

setTimeout(...)
it delegates the timer to Web APIs.

Call Stack
    ↓
 Web APIs
 Callback Queue

After the timer finishes:

() => console.log("Timer")

moves into the Callback Queue.

Callback Queue

waiting to execute.

Event Loop

The Event Loop constantly checks:
Is Call Stack empty?

If yes:

Move callback from Queue
        ↓
     Call Stack

and execute it.

Complete Flow

For:
console.log("Start");

setTimeout(() => {
    console.log("Timer");
}, 2000);

console.log("End");
## Step 1
Call Stack

console.log("Start")

Output:

Start
## Step 2
setTimeout

Timer goes to Web APIs.

Call Stack → Web APIs
## Step 3
console.log("End")

Output:

End
## Step 4

After 2 seconds:

Callback Queue

gets:
() => console.log("Timer")
## Step 5

Event Loop checks stack.

Stack empty?

YES.

Move callback to stack.

Output:

Timer

Final Output:
Start
End
Timer
Node.js Interview Follow-Up
Is Node.js also single-threaded?

Answer:

JavaScript execution in Node.js is single-threaded because it uses one main call stack. However, Node.js uses libuv (written in C/C++) and a thread pool internally to handle asynchronous I/O operations such as file system access, networking, and database operations.

So:

JavaScript Thread → Single
I/O Operations → Multi-threaded (libuv)
5-Mark Interview Answer

V8 is Google's JavaScript engine used in Chrome and Node.js. It executes JavaScript by converting it into machine code using Just-In-Time (JIT) compilation, which improves performance. JavaScript is called single-threaded because it has one call stack and executes one task at a time. Asynchronous operations like setTimeout, fetch, and DOM events are handled outside the call stack by Web APIs (or libuv in Node.js). Once completed, their callbacks are placed in the Callback Queue. The Event Loop continuously checks whether the Call Stack is empty and moves callbacks from the queue to the stack for execution. This allows JavaScript to handle asynchronous tasks while remaining single-threaded.


## A3 Explain the 8 JavaScript Data Types. What is Type Coercion (Implicit vs Explicit)?
1. JavaScript Data Types

JavaScript has 8 data types.

7 Primitive Types
1.String
2.Number
3.Boolean
4.Undefined
5.Null
6.Symbol
7.BigInt
1 Non-Primitive Type
8.Object
Primitive Data Types
1. String:

Represents text.

let name = "Ali";
typeof name; // "string"
2. Number:

Represents integers and decimals.

let age = 25;
let price = 99.99;
typeof age; // "number"
3. Boolean:

Represents true or false.

let isLoggedIn = true;
typeof isLoggedIn; // "boolean"
4. Undefined:

A variable declared but not assigned a value.

let x;
console.log(x); // undefined
typeof x; // "undefined"
5. Null:

Represents intentional absence of value.

let user = null;
Famous Interview Question
typeof null; // "object"

Why?

Because of a bug in JavaScript's first implementation (1995).

It was never fixed because changing it would break old websites.

Interview Answer:

typeof null returns "object" due to a historical bug in JavaScript that was preserved for backward compatibility.

Memorize this.
6. Symbol:

Used for creating unique identifiers.

const id1 = Symbol("id");
const id2 = Symbol("id");

console.log(id1 === id2);

Output:

false

Every Symbol is unique.
7. BigInt:

Used for very large integers beyond Number's safe limit.

const big = 123456789012345678901234567890n;
typeof big; // "bigint"
8. Object (Non-Primitive):

Objects store collections of data.

const user = {
  name: "Ali",
  age: 25
};

Arrays and functions are also objects internally.

typeof [];          // "object"
typeof function(){} // "function"
What is Type Coercion?

Type coercion means:

JavaScript automatically or manually converts one data type into another.

There are two types:

Implicit Coercion
Explicit Coercion
1. Implicit Coercion

JavaScript automatically converts types.

Example 1
console.log("5" + 2);
Output:
"52"Number 2 is converted to a string.

Example 2
console.log("5" - 2);

Output:

3

String "5" is converted to a number.
Example 3
console.log(true + 1);

Output:

2

Because:
true = 1
false = 0
Why Implicit Coercion Can Be Dangerous

Because results may be unexpected.

console.log("5" + 1);

Output:

"51"

while

console.log("5" - 1);

Output:

4

Different operators behave differently.

This can introduce bugs.

2. Explicit Coercion

The programmer intentionally converts a value.

Convert to Number
Number("123");

Output:

123
Convert to String
String(123);

Output:

"123"
Convert to Boolean
Boolean(1); // true
Boolean(0); // false

Examples:

Boolean("Hello"); // true
Boolean("");      // false
== vs ===

This is one of the most asked interview questions.

Double Equals (==)

Checks value only.

Allows type coercion.

console.log(5 == "5");

Output:

true

Because JavaScript converts "5" to 5.

Triple Equals (===)

Checks value AND type.

No coercion.

console.log(5 === "5");

Output:

false

Because:

Number !== String
Another Example
false == 0;

Output:

true

Because coercion happens.

But:

false === 0;

Output:

false
Why is === Safer?

Because it prevents unexpected type conversions.

if (userAge === 18)

is more predictable than

if (userAge == 18)
5-Mark Interview Answer

JavaScript has 8 data types: 7 primitive types—String, Number, Boolean, Undefined, Null, Symbol, and BigInt—and 1 non-primitive type, Object. A famous JavaScript quirk is that typeof null returns "object" because of a historical bug kept for backward compatibility. Type coercion means converting one data type to another. Implicit coercion happens automatically, such as "5" + 2 resulting in "52" or "5" - 2 resulting in 3. Explicit coercion is done manually using functions like Number(), String(), and Boolean(). The == operator performs type coercion before comparison, while === compares both value and type without coercion. Therefore, === is safer and preferred in modern JavaScript because it avoids unexpected behavior.


## A4 Primitive vs Non-Primitive Data Types in JavaScript ?
1. Primitive Data Types (Stored by Value)

Primitive values hold the actual data directly.

Types:

1.String
2.Number
3.Boolean
4.Undefined
5.Null
6.BigInt
7.Symbol
8.Memory Storage

Primitives are typically stored in the Stack.
let a = 10;
let b = a;
Memory:

Stack
-----
a = 10
b = 10

Each variable has its own copy of the value.

2. Non-Primitive (Reference) Data Types

These include:

Object
Array
Function
Date
Map
Set
Memory Storage :

The actual object is stored in the Heap.

The variable stores only a reference (address) to that object.

let person = {
  name: "Ali"
};

Memory:

Stack                 Heap
------               ----------------
person ----------->  { name: "Ali" }
3. What Happens When You Copy a Primitive Variable?

A new independent copy is created.

let x = 100;
let y = x;

y = 200;

console.log(x); // 100
console.log(y); // 200
Why?

Because y gets a copy of the value, not a reference.

Stack
-----
x = 100
y = 200

Changing y does not affect x.

4. What Happens When You Copy an Object or Array?

Only the reference is copied.

let obj1 = {
  name: "Ali"
};

let obj2 = obj1;

Memory:

Stack
-----
obj1 ----\
          \
obj2 ------> Heap
             { name: "Ali" }

Both variables point to the same object.

5. Object Mutation Example (Important Interview Question)
let person1 = {
  name: "Ali"
};

let person2 = person1;

person2.name = "Ahmed";

console.log(person1.name); // Ahmed
console.log(person2.name); // Ahmed
Output
Ahmed
Ahmed
Why?

person1 and person2 reference the same object in heap memory.

When person2.name changes, the shared object changes.

Array Example
let arr1 = [1, 2, 3];
let arr2 = arr1;

arr2.push(4);

console.log(arr1); // [1,2,3,4]
console.log(arr2); // [1,2,3,4]

Again, both variables point to the same array.

One-Line Interview Answer

Primitive data types are stored by value (typically in the stack), so copying them creates an independent copy. Non-primitive data types such as objects and arrays are stored in the heap, and variables hold references to them. When a reference type is copied, both variables point to the same object, so changes through one variable are reflected in the other.

Extra Interview Tip: If asked, "Are arrays primitive or non-primitive?" answer:

Arrays are non-primitive because arrays are objects in JavaScript. They are stored in heap memory and copied by reference.


 1. Primitive Passed to a Function

Primitives are copied.
function changeValue(num) {
    num = 100;
}

let x = 10;

changeValue(x);

console.log(x);
Output:
10
Why?

When the function is called:

changeValue(x);

JavaScript creates a copy of x.

Before Call

x = 10

Function receives:

num = 10

Inside function:

num = 100;

Only num changes.

x = 10
num = 100

Original value remains unchanged.

2. Object Passed to a Function
function updatePerson(person) {
    person.name = "Ahmed";
}

let user = {
    name: "Ali"
};

updatePerson(user);

console.log(user.name);
Output
Ahmed
Why?

The object lives in Heap memory.

Stack                    Heap
-----                   ----------------
user ------------->     { name: "Ali" }

When passed to the function:

updatePerson(user);

The reference is copied.

user ------\
            \
person ------> { name: "Ali" }

Both references point to the same object.

Changing:

person.name = "Ahmed";

changes the shared object.

3. Is JavaScript Truly Pass-by-Reference?
Answer: No.

JavaScript is not pass-by-reference.

It is pass-by-value.

For objects, the value passed happens to be a reference.

This is often called:

Pass-by-sharing
or
Pass-reference-by-value

4. Proof: Reassigning the Object Does NOT Affect Original

If JS were truly pass-by-reference, this would change the original object.

function replacePerson(person) {
    person = {
        name: "Ahmed"
    };
}

let user = {
    name: "Ali"
};

replacePerson(user);

console.log(user.name);
Output
Ali
Why?

Function gets a copy of the reference.

Initially:

user ------\
            \
person ------> { name: "Ali" }

Then:

person = {
    name: "Ahmed"
};

Now:

user ---------> { name: "Ali" }

person -------> { name: "Ahmed" }

person now points to a completely new object.

user remains unchanged.

This proves JavaScript is not true pass-by-reference.

5. Mutating Properties DOES Affect Original
function updatePerson(person) {
    person.name = "Ahmed";
}

let user = {
    name: "Ali"
};

updatePerson(user);

console.log(user.name);
Output
Ahmed

Because both references point to the same object.

Compare Both Cases
Case 1: Reassign Object
function test(obj) {
    obj = { name: "Ahmed" };
}

let user = { name: "Ali" };

test(user);

console.log(user.name);

Output:

Ali

Original unchanged.

Case 2: Mutate Object
function test(obj) {
    obj.name = "Ahmed";
}

let user = { name: "Ali" };

test(user);

console.log(user.name);

Output:

Ahmed

Original changed.


## A6 1. What is a Function in JavaScript?

A function is a reusable block of code that performs a specific task.

Why do we use functions?

Without functions, we would have to write the same code repeatedly.

Problem it solves
Code reusability
Better organization
Easier maintenance
Avoids duplication (DRY Principle)
Example:
function greet() {
    console.log("Hello");
}

greet();
output:
Hello
2. Function Declaration Syntax with Parameters
Syntax
function functionName(parameter1, parameter2) {
    // code
    return value;
}
Example:
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));

Output:
30
Interview Point
a and b are parameters
10 and 20 are arguments
3. Hoisting of Function Declarations
Is a function declaration hoisted?
 Yes

Function declarations are completely hoisted in JavaScript.

Example:
sayHello();

function sayHello() {
    console.log("Hello");
}

Output:
Hello
JavaScript internally treats it like:

function sayHello() {
    console.log("Hello");
}

sayHello();
Can we call it before its definition?
 Yes, for function declarations.

Function Expression Example
sayHi();

const sayHi = function () {
    console.log("Hi");
};

Output:
ReferenceError
4. Difference Between Parameter and Argument.
| Parameter                               | Argument                                  |
| --------------------------------------- | ----------------------------------------- |
| Variables listed in function definition | Actual values passed during function call |
| Placeholder                             | Real data                                 |
| Defined when creating function          | Supplied when calling function            |

Example:
function greet(name) { // parameter
    console.log(name);
}

greet("Ali"); // argument
5. What Does a Function Return if No Return Statement Exists?

If no return statement is written, JavaScript automatically returns:

undefined
Example:
function test() {
    console.log("Hello");
}

let result = test();

console.log(result);

Output:
Hello
undefined
Interview Point

Every JavaScript function returns something.

If no explicit return is provided, it returns:

undefined
6. Real-World Example: Validate User Age
Example:
function validateAge(age) {
    if (age >= 18) {
        return "Eligible";
    }

    return "Not Eligible";
}

console.log(validateAge(20));
console.log(validateAge(15));
Output:

Eligible
Not Eligible
More Realistic Version:
function validateAge(age) {
    return age >= 18;
}

if (validateAge(22)) {
    console.log("User can register");
} else {
    console.log("Access denied");
}
Perfect 5-Mark Interview Answer

A function in JavaScript is a reusable block of code used to perform a specific task and avoid code duplication.

Syntax:

function add(a, b) {
    return a + b;
}

Here, a and b are parameters. When calling add(5, 10), 5 and 10 are arguments.

Function declarations are fully hoisted, so they can be called before their definition.

If a function does not contain a return statement, it automatically returns undefined.

Example:

function validateAge(age) {
    return age >= 18;
}

This function returns true if the user is 18 or older, otherwise false. Functions in JavaScript are also objects and can have properties and methods.

This answer is interview-ready and suitable for both freshers and experienced JavaScript developers.


#   J S - T h e o r y  
 