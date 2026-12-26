- # Introduction to JavaScript

## Overview

- **High-Level Language:** JavaScript is a high-level programming language that is easily understood by humans.
- **Scripting Language:** JavaScript is a scripting programming language, meaning it uses an interpreter for code execution.
- **Purpose:** Used for adding functionality to webpages and dynamically updating webpage content.
- **File Extension:** JavaScript files must be saved using the `.js` extension.

---

## Ways to Execute JavaScript

There are **2 ways** to execute a JavaScript file:

1. **Browser Side**
2. **Server Side**

---

### 1. Browser Side Execution

There are three ways to run JavaScript in a browser:

1. **Inside `<head>` Tag:** Use the `<script>` tag inside the HTML `<head>` section.
2. **Inside `<body>` Tag:** Use the `<script>` tag inside the HTML `<body>` section.
3. **External JavaScript File:** Create a separate file saved with the `.js` extension and link it to the HTML file using the `<script>` tag with the `src` attribute.

**Syntax:**

```html
<body>
    <script src="filename.js"></script>
</body>
```

---

### 2. Server Side Execution

- **Runtime Environment:** To execute JavaScript on the server side, we use **Node.js**, which is a runtime environment for running JavaScript outside the browser.
- **Verify Installation:** After installing Node.js, verify that it is installed properly using either of the following terminal commands:

```bash
node -v
# or
node --version
```

- **Run a JavaScript File:** Execute a JavaScript file on the server side using the following command:

```bash
node filename.js
```

---

## History of JavaScript

1. **Creator & Year:** JavaScript was introduced in **1997** by **Brendan Eich** *(Note: created in 1995 and standardized as ES1 in 1997)*.
2. **Naming Evolution:** It was initially named **Mocha**, later renamed to **LiveScript**, and finally named **JavaScript** as a marketing strategy to capitalize on the popularity of Java at that time.
3. **ECMAScript (ES) Versions:**
   - **ES1:** 1997
   - **ES2:** 1998
   - **ES3:** 1999
   - **ES5:** 2009
   - **ES6:** 2015
4. **Introduction of Node.js:** In **2009**, Node.js was introduced, enabling JavaScript execution on the server side.
5. **ES6 Features:** ES6 introduced major modern specifications including `let`, `const`, arrow functions, classes, spread and rest operators, etc.

- # Specifications and Features of JavaScript

## Overview

1. **Interpreted Language:** Executes code line by line.
2. **Dynamically Typed Language:** No need to declare variable data types explicitly.
3. **Loosely Typed Language:** Does not enforce strict syntax rules (such as mandatory semicolons).
4. **Object-Oriented Programming (OOP):** Objects can be created directly without defining a class first.
5. **Synchronous:** Executes code line by line, from top to bottom and left to right.
6. **Blocking in Nature:** Does not execute the next task until the previous task is completed.
7. **Single-Threaded:** Executes only one task at a time.

---

## Detailed Features

### 1. Interpreted Language

- JavaScript executes code line by line, one statement after another.

---

### 2. Dynamically Typed Language

- While creating variables, there is no need to specify the data type.

**Example:**

```java
// Java (Statically Typed -> Must mention data type)
int a = 10;
```

```javascript
// JavaScript (Dynamically Typed -> No need to mention data type)
let a = 10;
```

---

### 3. Loosely Typed Language

- JavaScript does not follow overly strict syntax rules.
- **Example:** Omitting a semicolon (`;`) at the end of a statement will not throw an error.

```javascript
console.log("Hello") // No error
console.log("Hello");
```

---

### 4. Single-Threaded

- JavaScript executes and performs only one task at a time using a single call stack.

---

### 5. Object-Oriented Programming (OOP)

- Objects can be created directly without creating classes first.
- JavaScript also supports OOP concepts such as classes, constructors, inheritance, and abstraction.

---

### 6. Synchronous

- JavaScript always executes code sequentially: top to bottom, left to right, and line by line.

---

### 7. Blocking in Nature

- Until the current task finishes executing, JavaScript will not execute the remaining code—effectively blocking subsequent lines from running.

- # Variables in JavaScript

## Overview

- **Definition:** Variables are containers used for storing data. At a given time, a variable can store one value, which can be updated later (unless declared with `const`).
- **Keywords:** JavaScript provides **3 keywords** to create variables: `var`, `let`, and `const`.

**Syntax:**

```javascript
keyword identifier = value;
```

**Example:**

```javascript
var a = 10;
let b = 30;
const c = 40;
```

---

## Variable Lifecycle Concepts

### 1. Declaration

- Declaring a variable for the first time creates a memory location for it (default value is `undefined`).

**Example:**

```javascript
let a; // undefined
var b; // undefined
```

---

### 2. Initialization

- Assigning a value to an already declared variable.

**Example:**

```javascript
let a;   // Declaration
a = 200; // Initialization
```

---

### 3. Declaration + Initialization

- Declaring a variable and assigning it a value at the exact same time.

**Example:**

```javascript
const c = 400;
```

---

### 4. Redeclaration

- Declaring a variable again using the same identifier name when it has already been declared in the same scope.

**Example:**

```javascript
var a;   // Declaration
a = 300; // Initialization
var a;   // Redeclaration
```

---

### 5. Reinitialization

- Reassigning a new value to an existing variable.

**Example:**

```javascript
var a;          // Declaration
a = 300;        // Initialization
console.log(a); // 300

var a;          // Redeclaration
a = "hello";    // Reinitialization
console.log(a); // "hello"
```

---

## Difference Between `var`, `let`, and `const` (Important)

1. **Scope:** The top-level scope of `var` is **Global Scope**, whereas for `let` and `const` it is **Script Scope**.
2. **Immutability of Binding:** Variables declared using the `const` keyword are constant and cannot be reassigned/changed later.

### Comparison Table

| Feature | `var` (Global Scope) | `let` (Script Scope) | `const` (Script Scope) |
| :--- | :---: | :---: | :---: |
| **Declaration** | ✓ | ✓ | ✗ |
| **Initialization** | ✓ | ✓ | ✗ |
| **Declaration + Initialization** | ✓ | ✓ | ✓ |
| **Redeclaration** | ✓ | ✗ | ✗ |
| **Reinitialization** | ✓ | ✓ | ✗ |

- # Tokens in JavaScript

## Overview

- **Definition:** Tokens are the basic building blocks and essential components required for writing a JavaScript program.
- **Types of Tokens:** There are **4 types** of tokens in JavaScript:
  1. **Identifiers**
  2. **Keywords**
  3. **Literals**
  4. **Operators**

---

## 1. Identifiers

- **Definition:** An identifier is a name given to a variable, class, or function.
- **Rules & Regulations for Declaring Identifiers:**
  1. Must **not** start with a number, though it can contain numbers after the first character.
  2. Reserved **keywords** are not allowed as identifiers.
  3. **Whitespace** (spaces) is not allowed.
  4. **Special characters** are not allowed except `$` and `_`.
  5. Should follow the **camelCase** naming convention.

---

## 2. Keywords

- **Definition:** Keywords are reserved or predefined words in JavaScript that carry a special built-in meaning.
- **Examples:** `let`, `var`, `const`, `if`, `else`, `for`, etc.

---

## 3. Literals

- **Definition:** Literals are the fixed values assigned directly to variables, and they can be of any data type (such as numbers, strings, booleans, etc.).

---

## 4. Operators

- **Definition:** Operators are symbols used to perform specific operations on operands (values or variables).

---

### 4.1 Arithmetic Operators

- Used for performing mathematical operations on numeric data types.
- **Operators:** `+`, `-`, `*`, `/`, `%`, `**` (exponentiation/power), `++`, `--`.

#### Increment Operator (`++`)

- Used for adding or incrementing a numeric value by `1`. It has two forms:
  1. **Pre-Increment (`++variableName`):** Increments the value first, and then returns the updated value.
  2. **Post-Increment (`variableName++`):** Returns the current value first, and then increments the value afterward.

---

### 4.2 Comparison Operators

- Used for comparing two values; always returns a boolean (`true` or `false`).
- **Operators:** `>`, `<`, `>=`, `<=`, `!=`, == ,=== .

#### Difference Between == and ===

| Operator | Name                                   | Behavior                                                                    |
| :------- | :------------------------------------- | :-------------------------------------------------------------------------- |
| ==       | Loose Equality                         | Compares **values only** (performs implicit type coercion if types differ). |
| ===      | Strict Equality ("Strictly Equals To") | Compares **both value and data type** without type coercion.                |

---

### 4.3 Logical Operators

- Used for combining or evaluating multiple conditions.
- **Operators:**
  - **`&&` (Logical AND):** Returns `true` if **all** conditions are satisfied.
  - **`||` (Logical OR):** Returns `true` if **at least one** condition is satisfied.
  - **`!` (Logical NOT):** Reverses the boolean result—returns `true` if the value is `false`, and `false` if the value is `true`.

---

### 4.4 Assignment Operators

- **Basic Assignment (`=`):** Used to assign a value to a variable.
- **Compound Assignment Operators:** Combinations of arithmetic and assignment operators used to update a variable concisely:
  - `+=`, `-=`, `*=`, `/=`, `%=`, `**=`

---

### 4.5 `typeof` Operator

- Used to check what type of data is stored in a variable; returns a string indicating the data type.

**Syntax:**

```javascript
typeof value;
```

**Example:**

```javascript
let b = "hello welcome";
console.log(typeof b); // "string"
```

---

### 4.6 Ternary Operator (`? :`)

- A shorthand way of writing an `if...else` conditional statement that reduces syntax.

**Syntax:**

```javascript
condition ? "truthy statement" : "falsy statement";
```

- # Data Types and Functions Basics in JavaScript

## Overview of Data Types

- **Definition:** Data types specify what type or kind of data is stored in a variable.
- **Categories:** There are **2 main types** of data types in JavaScript:
  1. **Primitive Data Types**
  2. **Non-Primitive Data Types**

---

## 1. Primitive Data Types

- **Characteristics:** Also known as **"single-value data types"** because they can store only one value at a time and are **immutable** in nature.
- **Types:** Number, BigInt, Boolean, Undefined, Null, `NaN` *(special numeric value)*, Symbol, and String.

---

### 1.1 Number

- Used for storing both integer and floating-point (decimal) values, including positive and negative numbers.
- **Safe Range:**
  - **Minimum Safe Integer:** `-(2**53 - 1)`
  - **Maximum Safe Integer:** `+(2**53 - 1)`

**Example:**

```javascript
let a = 10;
let b = 10.5;
let c = 2 ** 53 - 1;
let d = -(2 ** 53 - 1);
let e = -10;

console.log(typeof a); // "number"
console.log(typeof b); // "number"
console.log(typeof c); // "number"
console.log(typeof d); // "number"
console.log(typeof e); // "number"
```

---

### 1.2 BigInt

- Used for storing integer values outside the safe `Number` range.
- Must be suffixed with `'n'` or created using the `BigInt()` constructor.
- **Constraint:** Arithmetic operations cannot be performed directly between a `Number` and a `BigInt` without explicit conversion.

**Example:**

```javascript
let a = 10;
let b = 10n;
let c = BigInt(10);

console.log(typeof a); // "number"
console.log(typeof b); // "bigint"
console.log(typeof c); // "bigint"

// let a1 = 10 + 10n; // TypeError: Cannot mix BigInt and other types
let a1 = BigInt(10) + 10n;
console.log(a1); // 20n
```

---

### 1.3 Boolean

- Represents a logical entity with two possible values: `true` or `false`.
- Comparison operators always evaluate to a `Boolean` value.

**Example:**

```javascript
let a = true;
let b = false;

console.log(a, typeof a); // true "boolean"
console.log(b, typeof b); // false "boolean"
```

---

### 1.4 Undefined

- When a variable is declared without assigning a value, JavaScript automatically assigns `undefined`.
- It is an **implicit** way of indicating that nothing is assigned to a variable yet (its value can be changed later).

**Example:**

```javascript
let c; // Declared, implicitly undefined
console.log(c, typeof c); // undefined "undefined"

c = "hello";
console.log(c); // "hello"
```

---

### 1.5 Null

- Represents an **explicit** assignment indicating that nothing (an empty or unknown value) is stored in a variable, which can be updated later.
- **Historical Bug:** `typeof null` always returns `"object"`, which is a well-known historical bug in JavaScript.

**Example:**

```javascript
let b = null;
console.log(b, typeof b); // null "object" -> historical bug
```

---

### 1.6 `NaN` (Not a Number)

- Stands for **Not a Number**.
- Returned whenever an arithmetic operation (except `+` with strings, which triggers concatenation) fails to produce a valid number.
- **Data Type:** `typeof NaN` is always `"number"`.

**Example:**

```javascript
let a = 10 * "sahil";
console.log(a, typeof a);   // NaN "number"

let b = 10 + " Sahil";
console.log(b, typeof b);   // "10 Sahil" "string" (concatenation special case)

console.log("hello" + 2);   // "hello2" (concatenation)
console.log("hello" - 2);   // NaN
console.log("hello" * 2);   // NaN
```

---

### 1.7 Symbol

- Used for creating guaranteed **unique values**, commonly used as unique keys for object properties.

**Example:**

```javascript
let a = 200;
let b = Symbol(200);

console.log(a == b);      // false
console.log(a === b);     // false
console.log(a, typeof a); // 200 "number"
console.log(b, typeof b); // Symbol(200) "symbol"
```

---

### 1.8 String

- Used for storing textual data (sequences of characters).

**Example:**

```javascript
let a = "Sahil";

console.log(a[0]);        // "S"
console.log(a.length);    // 5
console.log(a.charAt(3)); // "i"
```

---

## 2. Non-Primitive Data Types

- **Characteristics:** Used for storing collections of values, which is why they are known as **"multi-valued data types"**.
- **Mutability:** Non-primitive data types are **mutable** in nature (their contents can be modified).
- **Types:** **Arrays**, **Functions**, and **Objects**.

---

## Functions (Overview)

- **Definition:** A function is a reusable set of instructions used to perform a specific task, created using the `function` keyword.
- **Reusability:** A function can be called (invoked) any number of times.

**Syntax:**

```javascript
// Function Declaration
function functionName(p1, p2) {
    // block of code
}

// Function Calling / Invoking
functionName(argument1, argument2);
```

---

### Parameters vs. Arguments

| Concept | Description |
| :--- | :--- |
| **Parameters** | Placeholder variables listed in the function definition to receive argument values. Their default value is `undefined`. |
| **Arguments** | Actual values passed to the parameters when calling/invoking the function. Ideally, the number of arguments matches the number of parameters. |

- **Local Scope:** Variables declared inside a function—including its parameters—belong to the function's **Local Scope** and cannot be accessed outside the function.

---

### Return Statement

- The `return` statement is used to send a value back from a function to the caller.
- **Default Return:** If no `return` statement is provided, the function automatically returns `undefined`.
- **Rules of `return`:**
  1. Should be placed at the end of the function's execution path.
  2. A function can return only **one** value (if comma-separated values are passed like `return 1, 2;`, only the last value is returned).
  3. **Unreachable Code:** Any code written after a `return` statement inside the same block will never execute and is known as an **"unreachable block of code"**.

- # Type Casting / Type Conversion / Type Coercion in JavaScript

## Overview

- **Definition:** Type casting (also known as type conversion or type coercion) is the process of converting one data type into another data type.
- **Types of Type Casting:** There are **2 types** in JavaScript:
  1. **Implicit Type Casting** (Automatic coercion by JavaScript)
  2. **Explicit Type Casting** (Manual conversion by the developer)

---

## 1. Implicit Type Casting (Type Coercion)

- **Definition:** Implicit type casting is the process of converting one data type into another **automatically**, performed behind the scenes by the JavaScript engine.

**Basic Examples:**

```javascript
console.log(true + false + 5); // true = 1, false = 0 -> Output: 6
console.log("10" - 5);         // "10" -> 10 -> 10 - 5 -> Output: 5
```

---

### 1.1 Implicit Conversion to String

- **Trigger:** Triggered whenever the `+` operator is used and **at least one operand is a string**.
- **Rule:** JavaScript prioritizes string concatenation over mathematical addition.

**Examples:**

```javascript
console.log("5" + 2);           // "52" (number 2 becomes "2")
console.log(2 + 3 + "5");       // "55" (2 + 3 = 5 first, then 5 + "5" = "55")
console.log("5" + 2 + 3);       // "523" ("5" + 2 = "52" first, then "52" + 3 = "523")
console.log("Hello " + true);   // "Hello true"
console.log("Value: " + null);  // "Value: null"
console.log("Val: " + undefined); // "Val: undefined"
console.log([1, 2] + [3, 4]);   // "1,23,4" (arrays convert to strings first)
```

---

### 1.2 Implicit Conversion to Number

- **Trigger:** Triggered by all other mathematical operators (`-`, `*`, `/`, `%`, `**`), the unary `+` operator, and relational comparisons (`>`, `<`, `>=`, `<=`).

**Examples:**

```javascript
// Mathematical operators (-, *, /, %, **)
console.log("10" - 5);      // 5 ("10" becomes 10)
console.log("10" * "2");    // 20 (both become numbers)
console.log("20" / 4);      // 5
console.log("10" - "abc");  // NaN ("abc" cannot become a valid number)

// Unary plus (+)
console.log(+"42");         // 42 (quickest way to convert string to number)
console.log(+true);         // 1
console.log(+false);        // 0
console.log(+null);         // 0
console.log(+undefined);    // NaN

// Booleans, null, and undefined in math
console.log(5 + true);      // 6 (true becomes 1)
console.log(5 + false);     // 5 (false becomes 0)
console.log(5 + null);      // 5 (null becomes 0)
console.log(5 + undefined); // NaN (undefined becomes NaN)
```

---

### 1.3 Implicit Conversion to Boolean (Truthy & Falsy)

- **Trigger:** Triggered inside conditional contexts such as `if` statements, loops (`while`, `for`), ternary operators (`? :`), and logical operators (`&&`, `||`, `!`).
- **The 8 Falsy Values:** Only **8 values** convert to `false`:
  1. `false`
  2. `0`
  3. `-0`
  4. `0n` (BigInt zero)
  5. `""` (empty string)
  6. `null`
  7. `undefined`
  8. `NaN`
- **Truthy Values:** Every value other than these 8 falsy values converts to `true` (including `"0"`, `[]`, and `{}`).

**Examples:**

```javascript
if ("hello") {
    console.log("Runs!");   // Non-empty string -> true
}

if (0) {
    console.log("Skipped"); // 0 -> false
}

// Logical NOT (!) forces boolean conversion
console.log(!"hello");      // false
console.log(!!0);           // false (double !! converts any value to its boolean)
console.log(!!"0");         // true (non-empty string is truthy)
console.log(!![]);          // true (empty array is truthy)
console.log(!!{});          // true (empty object is truthy)
```

---

### 1.4 Loose Equality ( == ) Coercion Rules

- **Rule:** When comparing different types with == , JavaScript attempts to convert both sides to numbers before comparing, with a few famous special exceptions.

**Examples:**

```javascript
console.log("5" == 5);          // true ("5" -> 5)
console.log(true == 1);         // true (true -> 1)
console.log(false == 0);        // true (false -> 0)
console.log("" == 0);           // true ("" -> 0)
console.log(" 
	 " == 0);     // true (whitespace-only string -> 0)
console.log([5] == 5);          // true ([5] -> "5" -> 5)

// Famous special exceptions
console.log(null == undefined); // true (they only equal each other, nothing else)
console.log(null == 0);         // false (null does NOT convert to 0 in ==)
console.log(NaN == NaN);        // false (NaN is never equal to anything, even itself
```

- # Explicit Type Casting in JavaScript

## Overview

- **Definition:** Explicit type casting is the process of converting one data type into another **manually**, performed intentionally by the developer.
- **Core Methods:** There are **3 primary methods** covered here:
  1. `parseInt()`
  2. `parseFloat()`
  3. `toString()`

---

## 1. `parseInt()`

- **Purpose:** Converts a string into an integer (whole number without decimal values).
- **Behavior:** Parses the string character by character from left to right. It ignores leading whitespace, stops parsing at the first non-numeric character, and returns `NaN` if the first non-whitespace character cannot be converted into an integer.
- **Radix Support:** Accepts an optional second argument (`radix`) to specify the number base (such as base-2 for binary).

**Syntax:**

```javascript
parseInt(value, radix);
```

**Examples:**

```javascript
console.log(parseInt("42"));       // 42
console.log(parseInt("42.99"));    // 42 (drops decimal, does NOT round)
console.log(parseInt("  100px"));  // 100 (ignores leading spaces, stops at 'p')
console.log(parseInt("abc100"));   // NaN (first character is not a number)
console.log(parseInt("101", 2));   // 5 (binary base-2 to decimal)
```

---

## 2. `parseFloat()`

- **Purpose:** Converts a string into a floating-point number (preserves decimal values).
- **Behavior:** Parses the string character by character from left to right. It stops at the first invalid character (such as a second decimal point or letters) and returns `NaN` if the string does not start with a valid numeric value.

**Syntax:**

```javascript
parseFloat(value);
```

**Examples:**

```javascript
console.log(parseFloat("3.14"));        // 3.14
console.log(parseFloat("3.14.99"));     // 3.14 (stops at the second dot)
console.log(parseFloat("  99.95 USD")); // 99.95
console.log(parseFloat("1.5e3"));       // 1500 (supports scientific notation)
console.log(parseFloat("$50.00"));      // NaN (starts with '$')
```

---

## 3. `toString()`

- **Purpose:** Converts values of various data types (numbers, booleans, arrays, objects) into a `String` data type.
- **Base Conversion:** When called on a number, it accepts an optional `radix` argument to convert the number into a string representation in another base (such as binary or hexadecimal).

**Syntax:**

```javascript
variableName.toString();
```

**Examples:**

```javascript
// Numbers (with optional base/radix)
let num = 255;
console.log(num.toString());    // "255"
console.log(num.toString(2));   // "11111111" (binary)
console.log(num.toString(16));  // "ff" (hexadecimal)

// Other data types
console.log(true.toString());      // "true"
console.log([1, 2, 3].toString()); // "1,2,3"
console.log({ a: 1 }.toString());  // "[object Object]"
```

- # Output and Popup Methods in JavaScript

## Overview

JavaScript provides **5 primary methods** for displaying output, debugging, or interacting with users through browser dialogs:

1. `console` methods (`log()`, `warn()`, `error()`)
2. `document.write()` and `document.writeln()`
3. `alert()`
4. `confirm()`
5. `prompt()`

---

## 1. `console` Methods (Developer Debugging)

- **Purpose:** `console` is a built-in object used to print messages inside the browser's Developer Tools Console (`F12`). Regular users do not see these messages on the webpage itself.
- **Core Methods:**
  - **`console.log()`:** Prints general messages, variables, and data for testing and debugging.
  - **`console.warn()`:** Prints a warning message highlighted in yellow/orange with a warning icon (used for potential issues that do not crash the application).
  - **`console.error()`:** Prints an error message highlighted in red with a stack trace (used when something fails or breaks).

**Example:**

```javascript
console.log("User logged in successfully.");
console.warn("Password is weak. Consider updating it.");
console.error("Failed to fetch data from the server!");
```

---

## 2. `document.write()` and `document.writeln()`

- **Purpose:** Both methods write text or HTML directly onto the webpage itself.
- **Difference:**
  - **`document.write()`:** Outputs text normally without adding any trailing space or newline.
  - **`document.writeln()`:** Outputs text and adds a newline character (`
`) at the end. *(Note: Browsers ignore ` ` -----whitespace-----`
` in standard HTML and render it as a single space unless placed inside a `<pre>` tag).*

**Example:**

```javascript
document.write("<h1>Welcome to JavaScript</h1>");
document.write("Hello ");
document.write("World!");   // Output on page: Hello World!

document.writeln("Line 1");
document.writeln("Line 2"); // Output on page: Line 1 Line 2
```

---

## 3. `alert()` (Pop-Up Notification)

- **Purpose:** Displays a browser pop-up dialog box containing a message and an **OK** button.
- **Behavior:** Pauses script execution until the user clicks **OK**.
- **Return Value:** `undefined`

**Example:**

```javascript
alert("Form submitted successfully!");
```

---

## 4. `confirm()` (Pop-Up Yes/No Choice)

- **Purpose:** Displays a browser pop-up dialog box asking the user to verify an action, showing **OK** and **Cancel** buttons.
- **Return Value:** Returns a `Boolean` value:
  - Clicking **OK** returns `true`.
  - Clicking **Cancel** returns `false`.

**Example:**

```javascript
let isSure = confirm("Are you sure you want to delete this file?");

if (isSure) {
    console.log("File deleted.");
} else {
    console.log("Action canceled.");
}
```

---

## 5. `prompt()` (Pop-Up User Input)

- **Purpose:** Displays a browser pop-up dialog box with a text input field along with **OK** and **Cancel** buttons to collect user input.
- **Arguments:** Takes two arguments:
  1. `message`: Text displayed to the user.
  2. `defaultValue` *(optional)*: Pre-filled default value if the user does not enter anything.
- **Return Value:**
  - Clicking **OK** returns the entered value **always as a `String`** (even if the user types numbers).
  - Clicking **Cancel** returns `null`.

**Syntax:**

```javascript
prompt("Message", defaultValue);
```

**Examples:**

```javascript
let userName = prompt("Enter your name:", "Guest");

if (userName !== null && userName !== "") {
    console.log(`Hello, ${userName}!`);
} else {
    console.log("No name entered.");
}

// Tip: Convert prompt() input to a number before performing math
let age = Number(prompt("Enter your age:"));
console.log(age + 5);
```

---

## Summary Comparison Table

| Method | Displays Where? | Buttons / Input | Return Value |
| :--- | :--- | :--- | :--- |
| `console.log()` / `warn()` / `error()` | Browser DevTools Console | None | `undefined` |
| `document.write()` / `writeln()` | Directly on Webpage | None | `undefined` |
| `alert()` | Browser Pop-up Box | **OK** | `undefined` |
| `confirm()` | Browser Pop-up Box | **OK**, **Cancel** | `true` (OK) or `false` (Cancel) |
| `prompt()` | Browser Pop-up Box | Text field, **OK**, **Cancel** | `String` (OK) or `null` (Cancel) |

- # Hoisting and Temporal Dead Zone (TDZ) in JavaScript

## Overview

- **Definition:** Hoisting is JavaScript's default behavior where variable and function declarations are moved to the top of their containing scope during the memory creation phase, before any code is executed.
- **Important Rule:** Only **declarations** are hoisted—**initializations** (assigned values) remain in their original place.
- **Types of Hoisting:** There are **2 types** of hoisting in JavaScript:
  1. **Variable Hoisting**
  2. **Function Hoisting**

---

## How Hoisting Works Under the Hood

Before executing a single line of code, the JavaScript engine scans the script in **two phases**:

1. **Memory Creation Phase:** Allocates memory for all variable and function declarations.
2. **Code Execution Phase:** Executes code line by line from top to bottom.

---

## 1. Variable Hoisting

- **Definition:** Moving variable declarations to the top of their script or scope during the memory creation phase.
- **Behavior by Keyword:**
  - **`var`:** Hoisted to the top of its scope and automatically initialized with `undefined`. Accessing it before its declaration line returns `undefined` without throwing an error.
  - **`let` and `const`:** Hoisted to the top of their block/scope, **but NOT initialized**. They remain inside the **Temporal Dead Zone (TDZ)** until execution reaches their declaration line, throwing a `ReferenceError` if accessed early.

### 1.1 Hoisting with `var`

**Example:**

```javascript
console.log(username); // undefined (No error; hoisted with default value)
var username = "Rahul";
console.log(username); // "Rahul"
```

**How JavaScript Interprets the Code Above:**

```javascript
var username = undefined;
console.log(username);
username = "Rahul";
console.log(username);
```

---

### 1.2 Hoisting with `let` and `const`

**Example:**

```javascript
// Hoisted state at start of scope:
// var a = undefined;
// let b;   (in TDZ)
// const c; (in TDZ)

console.log(a); // undefined
console.log(b); // ReferenceError: Cannot access 'b' before initialization
console.log(c); // ReferenceError: Cannot access 'c' before initialization

var a = 10;
let b = 20;
const c = 30;

console.log(a); // 10
console.log(b); // 20
console.log(c); // 30
```

---

## 2. Temporal Dead Zone (TDZ)

- **Definition:** The Temporal Dead Zone (TDZ) is the time period between entering a scope/block and reaching the actual declaration line where a `let` or `const` variable is initialized.
- **Behavior:** During the TDZ, the variable exists in memory but is in an uninitialized state; attempting to access it throws a `ReferenceError`.
- **Why "Temporal"?** It depends on **time (order of execution)** rather than physical line position—for instance, a function written above `let x` can safely read `x` as long as that function is called *after* `let x` is declared.

### Visual Breakdown of TDZ

```javascript
{
    // --- TDZ for 'score' STARTS here (beginning of the block/scope) ---
    console.log("Code running normally..."); // Safe (does not access 'score')
    console.log(score); // ReferenceError: Cannot access 'score' before initialization

    // --- TDZ for 'score' ENDS at the declaration line below ---
    let score = 100;
    console.log(score); // 100 (Safe to access now)
}
```

### Uninitialized `let` Declaration

- Even if `let` is declared without an assigned value, the TDZ still ends at the declaration line because JavaScript initializes it to `undefined` on that line:

```javascript
// --- TDZ STARTS ---
console.log(x); // ReferenceError (Inside TDZ)
let x;          // --- TDZ ENDS here! ('x' is now initialized to undefined) ---
console.log(x); // undefined (Outside TDZ, no error)
x = 50;         // 50
```

---

## 3. Function Hoisting

- **Definition:** Moving function declarations to the top of their containing script or scope during the memory creation phase.

### 3.1 Function Declarations (Named Functions — Fully Hoisted)

- Standard named function declarations are hoisted **along with their entire function body**, allowing you to invoke them before their declaration line in the code.

**Example:**

```javascript
console.log(sum(10, 20)); // "Addition :-" then 30 (Works due to full hoisting)

function sum(a, b) {
    console.log("Addition :-");
    return a + b;
}
```

---

### 3.2 Function Expressions & Arrow Functions (Not Hoisted as Functions)

- When a function is assigned to a variable (`var`, `let`, or `const`), JavaScript applies **variable hoisting rules** instead of function hoisting rules.

#### 1. Assigned to `var` (Hoisted as `undefined`)

```javascript
sayHi(); // TypeError: sayHi is not a function
var sayHi = function () {
    console.log("Hi!");
};
```

#### 2. Assigned to `let` or `const` (Stuck in TDZ)

```javascript
sayBye(); // ReferenceError: Cannot access 'sayBye' before initialization
const sayBye = () => {
    console.log("Bye!");
};
```

---

## Summary Comparison Table

| Declaration Type | Hoisted? | Initial Value in Memory | Access Before Declaration |
| :--- | :---: | :--- | :--- |
| `var` | Yes | `undefined` | Returns `undefined` |
| `let` | Yes | Uninitialized (TDZ) | Throws `ReferenceError` |
| `const` | Yes | Uninitialized (TDZ) | Throws `ReferenceError` |
| Named Function (`function fn()`) | Yes | Full function definition | Executes normally |
| Function Expression / Arrow (`var`) | Yes | `undefined` | Throws `TypeError` |
| Function Expression / Arrow (`let`/`const`) | Yes | Uninitialized (TDZ) | Throws `ReferenceError` |

- # Strict Mode and the `arguments` Object in JavaScript

## Part 1: Strict Mode (`"use strict"`)

### Overview

- **Purpose:** Strict mode executes JavaScript code in a restricted, stricter variant that catches common coding mistakes and enforces cleaner syntax rules.
- **Activation:** The `"use strict";` directive must be placed at the **very top** of a script (for global strict mode) or at the top of a function body (for function-level strict mode).
- **Key Restrictions:**
  - Disallows using undeclared variables.
  - Disallows duplicate function parameter names.
  - Disallows using future reserved keywords (and `eval` or `arguments`) as variable or parameter identifiers.
  - Throws explicit errors instead of failing silently when modifying read-only or frozen properties.

---

### Sloppy Mode vs. Strict Mode Comparisons

#### 1. Undeclared Variables

- **Without Strict Mode (Sloppy Mode):** JavaScript assumes you meant to create a global variable and silently attaches it to the `window` object, risking accidental global namespace pollution.

```javascript
function demo() {
    x = 100; // Forgot 'let', 'const', or 'var'
}

demo();
console.log(x);        // 100
console.log(window.x); // 100
```

- **With Strict Mode:** Immediately stops execution and throws a `ReferenceError`, forcing explicit variable declarations (`let`, `const`, or `var`).

```javascript
"use strict";

function demo() {
    x = 100; // ReferenceError: x is not defined
}

demo();
```

---

#### 2. Duplicate Function Parameters

- **Without Strict Mode (Sloppy Mode):** Allows duplicate parameter names without warning; the second parameter silently overwrites the first.

```javascript
function add(a, a) {
    return a + a;
}

console.log(add(5, 10)); // 20 (10 + 10)
```

- **With Strict Mode:** Throws a `SyntaxError` before the function runs.

```javascript
"use strict";

function add(a, a) { // SyntaxError: Duplicate parameter name not allowed in this context
    return a + a;
}
```

---

#### 3. Modifying Read-Only or Frozen Properties

- **Without Strict Mode (Sloppy Mode):** Assigning a new value to a frozen object's property fails silently without throwing an error.

```javascript
const person = Object.freeze({ name: "Rahul" });
person.name = "Amit";
console.log(person.name); // "Rahul" (No error thrown)
```

- **With Strict Mode:** Refuses to fail silently and throws a `TypeError`.

```javascript
"use strict";

const person = Object.freeze({ name: "Rahul" });
person.name = "Amit"; // TypeError: Cannot assign to read only property 'name' of object
```

---

#### 4. Value of `this` Inside a Regular Standalone Function

- **Without Strict Mode (Sloppy Mode):** Calling a standalone function without an owning object sets `this` to the global `window` object.

```javascript
function checkThis() {
    console.log(this);
}

checkThis(); // Window { ... }
```

- **With Strict Mode:** Sets `this` to `undefined` inside standalone functions, protecting the global `window` object from accidental modification.

```javascript
"use strict";

function checkThis() {
    console.log(this);
}

checkThis(); // undefined
```

---

#### 5. Leading-Zero Octal Literals & Reserved Keywords

- **Without Strict Mode (Sloppy Mode):** Permits legacy leading-zero octal numbers (e.g., `010`) and certain future reserved keywords as identifiers.

```javascript
let num = 010;
console.log(num); // 8
```

- **With Strict Mode:** Bans ambiguous leading-zero octals (requiring `0o10` instead) and throws a `SyntaxError` when reserved keywords are used as identifiers.

```javascript
"use strict";

let num = 010; // SyntaxError: Octal literals are not allowed in strict mode
```

---

### Summary Table: Sloppy Mode vs. Strict Mode

| Feature / Scenario | Without Strict Mode (Sloppy) | With Strict Mode (`"use strict"`) |
| :--- | :--- | :--- |
| **Undeclared variable assignment** | Attaches to global `window` object | Throws `ReferenceError` |
| **Duplicate parameter names** | Allowed (last value overwrites earlier ones) | Throws `SyntaxError` |
| **Writing to `Object.freeze()` property** | Fails silently | Throws `TypeError` |
| **`this` in standalone function** | Global `window` object | `undefined` |
| **Leading-zero octal (`010`)** | Evaluated as octal (`8`) | Throws `SyntaxError` |
| **Reserved keywords as identifiers** | Allowed in some cases | Throws `SyntaxError` |

---

## Part 2: The `arguments` Object

### Overview

- **Definition:** The `arguments` object is a built-in, **array-like object** accessible inside all non-arrow functions that stores every argument passed during a function call.
- **Indexing:** It assigns a zero-based index (`0`, `1`, `2`, ...) to each passed argument and includes a `.length` property.
- **Important Limitation:** Because `arguments` is **array-like** and **not a true Array**, built-in array methods such as `.push()`, `.map()`, or `.reduce()` cannot be called directly on it without converting it first using `Array.from(arguments)` or `[...arguments]`.

**Example:**

```javascript
function calculateSum() {
    console.log(arguments);        // Arguments(3) [10, 20, 30]
    console.log(arguments.length); // 3
    console.log(arguments[1]);     // 20

    // Limitation: NOT a real array
    // arguments.push(40);         // TypeError: arguments.push is not a function

    // Convert to a real array to use array methods
    let realArray = Array.from(arguments);
    return realArray.reduce((sum, n) => sum + n, 0);
}

console.log(calculateSum(10, 20, 30)); // 60
```

---

### Arrow Function Exception

- Arrow functions do **not** have their own `arguments` object. Accessing `arguments` inside an arrow function looks up the outer scope or throws a `ReferenceError`. Use **rest parameters (`...args`)** instead.

```javascript
const arrowFn = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

arrowFn(1, 2, 3);
```

---

### How Strict Mode Affects `arguments`

#### 1. Parameter Syncing vs. Independence

- **Without Strict Mode (Synced):** Named parameters and `arguments` indices share the same memory reference; reassigning a parameter updates `arguments[i]`.

```javascript
function updateValue(a) {
    a = 500;
    console.log(a);            // 500
    console.log(arguments[0]); // 500 (Also changed)
}

updateValue(10);
```

- **With Strict Mode (Unlinked):** `arguments` acts as an independent snapshot of the original passed values; reassigning a parameter does **not** alter `arguments[i]`.

```javascript
"use strict";

function updateValue(a) {
    a = 500;
    console.log(a);            // 500
    console.log(arguments[0]); // 10 (Original value preserved)
}

updateValue(10);
```

---

#### 2. Using `arguments` as an Identifier

- **Without Strict Mode:** Allows declaring variables named `arguments`.

```javascript
let arguments = "hello";
console.log(arguments); // "hello"
```

- **With Strict Mode:** Treats `arguments` and `eval` like reserved keywords and throws a `SyntaxError`.

```javascript
"use strict";

let arguments = "hello"; // SyntaxError: Unexpected eval or arguments in strict mode
```

- # Types of Functions in JavaScript

## Overview

JavaScript supports **9 primary categories and patterns** of functions:

1. **Named Function (Function Declaration)**
2. **Anonymous Function**
3. **Nested Function**
4. **Arrow Function (=>)**
5. **Pure Function**
6. **Impure Function**
7. **Higher-Order Function (HOF)**
8. **Callback Function (CBF)**
9. **IIFE (Immediately Invoked Function Expression)**

---

## 1. Named Function (Function Declaration)

- **Definition:** A function defined using the `function` keyword followed by a specific identifier (name).
- **Hoisting:** Named functions are **fully hoisted** with their entire body, meaning they can be invoked before their declaration line in the code.

**Syntax:**

```javascript
function identifier(p1, p2, p3) {
    // Block of code
}
```

**Example:**

```javascript
greetUser("Rahul"); // Works due to hoisting -> "Hello, Rahul!"

function greetUser(name) {
    console.log(`Hello, ${name}!`);
}
```

---

## 2. Anonymous Function

- **Definition:** A function defined using the `function` keyword **without** an identifier (name).
- **Usage:** Usually stored inside a variable (as a **Function Expression**) or passed directly as an argument to another function. Unlike named functions, function expressions are **not hoisted** as functions.

**Syntax:**

```javascript
const variableName = function (p1, p2, p3) {
    // Block of code
};
```

**Example:**

```javascript
const sayHello = function () {
    console.log("Hi from an anonymous function!");
};

sayHello(); // "Hi from an anonymous function!"
```

---

## 3. Nested Function

- **Definition:** A function defined inside another function.
- **Scope Behavior:** The inner function has access to variables declared in the outer function (**lexical scope**), whereas the outer function cannot access variables declared inside the inner function.

**Syntax:**

```javascript
function outer() {
    // Outer block of code
    function inner() {
        // Inner block of code
    }
    inner();
}
```

**Example:**

```javascript
function outerFunction() {
    let outerVar = "I am outside";

    function innerFunction() {
        console.log(outerVar); // Can access outer variable
    }

    innerFunction(); // Must be called inside outerFunction
}

outerFunction(); // "I am outside"
```

---

## 4. Arrow Function (=>)

- **Definition:** Introduced in **ES6 (2015)**, arrow functions provide a concise, shorter syntax for writing functions. They do **not** have their own `this` binding or `arguments` object.

**Syntax:**

```javascript
const variableName = (p1, p2, p3) => {
    // Block of code
};
```

### Arrow Function Syntax Shortcuts

1. **Case 1: Single Statement (Omit `{ }`):** If the function body contains only one statement, curly braces `{ }` can be omitted.
   ```javascript
   const logMessage = msg => console.log(msg);
   logMessage("Single line without {}");
   ```
2. **Case 2: Single Parameter (Omit `( )`):** If there is only one parameter, parentheses `( )` around it are optional. *(If there are 2 or more parameters, `( )` is mandatory).*
   ```javascript
   const square = num => num * num;
   console.log(square(5)); // 25
   ```
3. **Case 3: Zero Parameters (Mandatory `( )` or `_`):** When there are no parameters, you must pass empty parentheses `( )` or use an underscore `_` (an unused parameter variable).
   ```javascript
   const greet = () => console.log("No parameters using ()");
   const greetAlt = _ => console.log("No parameters using _");
   greet();    // "No parameters using ()"
   greetAlt(); // "No parameters using _"
   ```

### Implicit vs. Explicit Return in Arrow Functions

| Return Type | Rule | Example |
| :--- | :--- | :--- |
| **Implicit Return** | Possible **only** in arrow functions. When `{ }` are omitted on a single expression, JavaScript automatically returns the result without the `return` keyword. | `const add = (a, b) => a + b;` |
| **Explicit Return** | Required whenever curly braces `{ }` are used (such as in multi-line blocks). Without `return`, the function returns `undefined`. | `const add = (a, b) => { return a + b; };` |

**Examples:**

```javascript
// Explicit Return
let addExplicit = (n1, n2) => {
    return n1 + n2;
};
console.log(addExplicit(10, 20)); // 30

// Implicit Return
let addImplicit = (n1, n2) => n1 + n2;
console.log(addImplicit(20, 10)); // 30
```

---

## 5. Pure Function

- **Definition:** A function that adheres to two strict rules:
  1. Given the **same inputs**, it always returns the **exact same output**.
  2. It produces **no side effects** (does not modify global or external variables, or mutate input objects/arrays).

**Example:**

```javascript
function sum(a, b) {
    return a + b;
}

console.log(sum(10, 20)); // Always 30
console.log(sum(10, 20)); // Always 30
```

---

## 6. Impure Function

- **Definition:** A function that produces different outputs for the same inputs, modifies external/global state (**side effects**), or relies on non-deterministic values (such as `Math.random()` or `Date.now()`).

**Example:**

```javascript
let count = 0; // External global variable

function increment(num) {
    count++; // Modifies external state (side effect)
    return num + count;
}

console.log(increment(1)); // 2
console.log(increment(1)); // 3
console.log(increment(1)); // 4
```

---

## 7. Higher-Order Function (HOF)

- **Definition:** A function that does at least one of the following:
  1. **Accepts another function** as an argument.
  2. **Returns a new function** as its output.
- **Built-in Examples:** Array methods such as `.map()`, `.filter()`, `.reduce()`, and `.forEach()` are Higher-Order Functions.

---

## 8. Callback Function (CBF)

- **Definition:** A function that is passed as an argument into another function (a Higher-Order Function) to be executed ("called back") inside it—either synchronously or after an asynchronous task finishes.

**Examples:**

```javascript
// Example 1: HOF and Callback interaction
function print1() {
    console.log("printing function");
    return 200;
}

function hof1(a) {
    console.log("higher order function");
    console.log(a);   // Logs function definition: [Function: print1]
    console.log(a()); // Invokes callback -> logs "printing function", returns 200
    return 300;
}

console.log(hof1(print1)); // print1 is the Callback Function; hof1 is the Higher-Order Function

// Example 2: Practical operation callback
function calculate(a, b, operation) {
    return operation(a, b);
}

const add = (x, y) => x + y;
const subtract = (x, y) => x - y;

console.log(calculate(10, 5, add));      // 15
console.log(calculate(10, 5, subtract)); // 5
```

---

## 9. IIFE (Immediately Invoked Function Expression)

- **Definition:** Stands for **Immediately Invoked Function Expression**. It is a function that executes immediately the moment it is defined and is invoked only once.
- **Purpose:** Creates a private scope so temporary variables (especially those declared with `var`) do **not** pollute the global scope.
- **Syntax Rule:** Always terminate an IIFE (or precede it) with a semicolon `;` to prevent syntax errors when combined with adjacent statements.

**Syntax:**

```javascript
(function () {
    // Block of code
})();
```

**Examples:**

```javascript
// Problem: Global scope pollution with var
var a = 100;
console.log(a); // 100

// Solution: Isolating variable inside an IIFE
(function () {
    var a = "hello";
    console.log(a); // "hello" (scoped strictly inside the IIFE)
})();

console.log(a); // 100 (Global variable remains unpolluted)

// Arrow function IIFE with arguments
((user) => {
    console.log(`Welcome, ${user}!`);
})("Amit");
```

- # Scope Chaining and Lexical Analysis in JavaScript

## Overview

- **Definition:** Scope chaining (also referred to as lexical scope lookup) is the mechanism JavaScript uses to resolve and access a variable by searching outward—starting from the current local scope and moving step by step through outer parent scopes until it reaches the global/script scope.
- **Error Handling:** If the JavaScript engine reaches the global scope and still cannot find the variable, it stops searching and throws a `ReferenceError`.

---

## How Scope Chaining Works (Step-by-Step Lookup Path)

```mermaid
flowchart TD
    A["1. Current Local Scope<br/>(Innermost Function / Block)"] -->|Not Found| B["2. Outer Parent Scope<br/>(Lexical Enclosing Scope)"]
    B -->|Not Found| C["3. Global / Script Scope<br/>(Top-Level Scope)"]
    C -->|Not Found| D["4. ReferenceError:<br/>&lt;variable&gt; is not defined"]
    A -->|Found| E["Use Variable Value"]
    B -->|Found| E
    C -->|Found| E
```
*Figure 1: Step-by-step variable resolution path along the JavaScript Scope Chain.*

1. **Current Local Scope:** First, JavaScript checks inside the immediate function or block where the variable is accessed.
2. **Outer Parent Scope:** If not found locally, it moves one level up to the enclosing parent function or block where that function was physically written (its **Lexical Scope**).
3. **Global / Script Scope:** It continues moving outward through every ancestor scope until reaching the top-level Global/Script scope.
4. **Not Found (`ReferenceError`):** If the variable does not exist anywhere along the chain, JavaScript throws `ReferenceError: <variable> is not defined`.

---

## Complete Example with Step-by-Step Lookup

```javascript
let globalVar = "I am Global"; // Level 3: Script / Global Scope

function outerFunction() {
    let outerVar = "I am Outer"; // Level 2: outerFunction Scope

    function innerFunction() {
        let innerVar = "I am Inner"; // Level 1: innerFunction Scope

        // Lookup 1: Found immediately in Level 1 (Local Scope)
        console.log(innerVar);  // Output: "I am Inner"

        // Lookup 2: Not in Level 1 -> Moves up to Level 2 -> Found!
        console.log(outerVar);  // Output: "I am Outer"

        // Lookup 3: Not in Level 1 -> Not in Level 2 -> Moves up to Level 3 -> Found!
        console.log(globalVar); // Output: "I am Global"

        // Lookup 4: Checks Level 1 -> Level 2 -> Level 3 -> Nowhere!
        console.log(unknownVar); // ReferenceError: unknownVar is not defined
    }

    innerFunction();
}

outerFunction();
```

---

## 3 Important Rules of Scope Chaining

### 1. One-Way Lookup Only (Inside $
ightarrow$ Out)

- Inner functions can access variables from outer parent functions, **but outer parent functions can never look inside inner functions**.

```javascript
function parent() {
    function child() {
        let secret = 123;
    }
    child();
    console.log(secret); // ReferenceError: secret is not defined
}

parent();
```

---

### 2. Variable Shadowing (Closest Variable Wins)

- If an inner scope and an outer scope declare variables with the same name, JavaScript stops searching the moment it finds the closest match in the inner scope, leaving the outer variable untouched.

```javascript
let color = "Blue"; // Outer variable

function paint() {
    let color = "Red";  // Shadows the outer 'color'
    console.log(color); // Output: "Red" (Stops at local scope)
}

paint();
console.log(color);     // Output: "Blue" (Outer variable remains unchanged)
```

---

### 3. Lexical Scoping (Where Written, Not Where Called)

- The scope chain is determined strictly by **where a function is defined (written)** in the source code, **not** where it is called (invoked).

```javascript
let name = "Global Rahul";

function printName() {
    console.log(name); // Written in Global Scope -> points to "Global Rahul"
}

function wrapper() {
    let name = "Local Amit";
    printName(); // Called inside wrapper(), NOT written inside wrapper()
}

wrapper(); // Output: "Global Rahul"
```

- # Closures in JavaScript

## Overview

- **Definition:** A closure is a memory structure created when an inner (nested) function accesses and remembers variables from its outer parent function's lexical scope, even after the outer function has finished executing.
- **Formula:** $	ext{Closure} = 	ext{Function} + 	ext{Its Lexical Environment (remembered outer variables)}$
- **Key Rules:**
  1. Closures are formed only within **nested functions**.
  2. A closure is created **only for the specific outer variables** that the inner function actually references (unused outer variables are garbage collected).
  3. If the nested function does not access any outer variables, **no closure is created**.

**Basic Example:**

```javascript
function outer() {
    let a = 100;
    const b = "hello";
    var c = 300; // Not accessed by inner() -> Not included in closure

    function inner() {
        console.log(a, b); // Closure created for 'a' and 'b' only
    }

    inner();
    return "heyy";
}

console.log(outer()); // 100 "hello", then "heyy"
```

---

## How Closures Work Under the Hood

```mermaid
flowchart LR
    A["1. outer() Executes<br/>Creates local variable 'count = 0'"] --> B["2. outer() Returns inner()<br/>outer() popped from Call Stack"]
    B --> C["3. Closure Preserved<br/>'count' kept alive in lexical environment"]
    C --> D["4. myCounter() Called<br/>Reads & updates preserved 'count'"]
```
*Figure 1: Lifecycle of a JavaScript closure preserving outer variables after the parent function finishes execution.*

- **Normal Garbage Collection:** Normally, when a function finishes running, all of its local variables are deleted from memory (garbage collected).
- **Closure Preservation:** When an outer function returns an inner function (or passes it elsewhere) that still references outer variables, JavaScript keeps those referenced variables alive in a private memory reference (the **closure**) attached to the inner function.

---

## Complete Example with Step-by-Step Execution

```javascript
function createCounter() {
    let count = 0; // Local variable inside outer function

    // Inner function accesses 'count' via scope chaining
    return function increment() {
        count++;
        console.log(count);
    };
}

// 1. createCounter() runs and finishes execution.
// Normally 'count' would be destroyed, but 'myCounter' keeps it alive in a closure!
const myCounter = createCounter();

// 2. Each time myCounter() is called, it remembers and updates the SAME 'count' variable
myCounter(); // Output: 1
myCounter(); // Output: 2
myCounter(); // Output: 3
```

### Step-by-Step Breakdown

1. `createCounter()` runs, initializes `count = 0`, and returns the `increment` function into `myCounter`.
2. `createCounter()` finishes execution and is popped off the Call Stack.
3. Because `increment` still references `count`, JavaScript preserves `count` inside a **Closure** attached to `myCounter`.
4. Each call to `myCounter()` finds `count` inside its closure, increments it, and retains the updated value for subsequent calls.

---

## 3 Important Properties & Real-World Uses of Closures

### 1. Data Privacy / Encapsulation

- Variables stored inside a closure cannot be accessed or modified directly from outside—they can only be interacted with through the returned inner functions, preventing accidental mutation.

```javascript
function bankAccount(initialBalance) {
    let balance = initialBalance; // Private variable (cannot be touched directly)

    return {
        deposit(amount) {
            balance += amount;
            console.log(`Deposited: ₹${amount} | Balance: ₹${balance}`);
        },
        checkBalance() {
            console.log(`Current Balance: ₹${balance}`);
        }
    };
}

const myAccount = bankAccount(1000);
myAccount.deposit(500);         // Output: Deposited: ₹500 | Balance: ₹1500
myAccount.checkBalance();       // Output: Current Balance: ₹1500
console.log(myAccount.balance); // Output: undefined (Completely private!)
```

---

### 2. Independent Memory Per Instance

- Every time the outer function is invoked, JavaScript creates a brand-new, separate execution context and closure instance.

```javascript
const counterA = createCounter();
const counterB = createCounter();

counterA(); // Output: 1
counterA(); // Output: 2
counterB(); // Output: 1 (Has its own separate 'count' variable!)
```

---

### 3. Function Factories (Custom Pre-Configured Functions)

- Closures allow you to generate specialized functions pre-configured with preset values.

```javascript
function multiplyBy(factor) {
    return function (number) {
        return number * factor;
    };
}

const double = multiplyBy(2); // Remembers factor = 2
const triple = multiplyBy(3); // Remembers factor = 3

console.log(double(5)); // Output: 10
console.log(triple(5)); // Output: 15
```

- # Call Stack in JavaScript

## Overview

- **Definition:** The Call Stack is a **Last-In, First-Out (LIFO)** data structure used by the JavaScript engine to keep track of function execution—knowing which function is currently running and where control should return once that function finishes.
- **Single-Threaded Nature:** Because JavaScript is single-threaded, it has **only one Call Stack** and can execute only one task at a time.
- **Execution Contexts:**
  - **Global Execution Context (GEC):** Created when the script starts running to execute top-level global code (often displayed as `(anonymous)` in browser DevTools).
  - **Function Execution Context (FEC):** Created every time a function is invoked; pushed onto the top of the stack during execution and popped off once the function completes.

---

## How the Call Stack Works (Step-by-Step)

```mermaid
flowchart TD
    A["1. Global Execution Context (GEC)<br/>Pushed onto bottom of stack"] --> B["2. Push FEC on Function Call<br/>New context added to top of stack"]
    B --> C["3. Execute Topmost Context<br/>Runs active function line by line"]
    C --> D["4. Pop FEC on Return / Finish<br/>Control returns to context below"]
    D --> E["5. Empty Stack<br/>GEC popped when all code finishes"]
```
*Figure 1: Lifecycle of Execution Contexts inside the JavaScript Call Stack (LIFO).*

1. **Global Execution Context (GEC):** When the script starts running, JavaScript pushes the Global Execution Context onto the bottom of the Call Stack.
2. **Push (`function()`):** Each time a function is invoked, JavaScript creates a new Function Execution Context (FEC) for it and pushes it onto the top of the stack.
3. **Execute:** JavaScript always executes the function currently at the very top of the stack. If that function calls another function, the new function is pushed onto the top and runs first.
4. **Pop (`return`):** When a function finishes execution (or hits a `return` statement), its execution context is popped off the top of the stack, and control returns to the context immediately below it.
5. **Empty Stack:** Once all global and function code finishes executing, the GEC is popped off, leaving the Call Stack empty.

---

## Complete Example with Stack Trace

```javascript
function third() {
    console.log("3. Inside third()");
}

function second() {
    console.log("2. Inside second()");
    third();
    console.log("4. Back in second()");
}

function first() {
    console.log("1. Inside first()");
    second();
    console.log("5. Back in first()");
}

first();
console.log("6. Global code done");
```

### Visual Movement of the Call Stack

1. `[ Global ]` $
ightarrow$ Script starts.
2. `[ first, Global ]` $
ightarrow$ `first()` is called; prints `"1. Inside first()"`.
3. `[ second, first, Global ]` $
ightarrow$ `second()` is called; prints `"2. Inside second()"`.
4. `[ third, second, first, Global ]` $
ightarrow$ `third()` is called; prints `"3. Inside third()"`.
5. `[ second, first, Global ]` $
ightarrow$ `third()` finishes and is popped; prints `"4. Back in second()"`.
6. `[ first, Global ]` $
ightarrow$ `second()` finishes and is popped; prints `"5. Back in first()"`.
7. `[ Global ]` $
ightarrow$ `first()` finishes and is popped; prints `"6. Global code done"`.
8. `[ ]` $
ightarrow$ Script finishes; `Global` is popped.

---

## Stack Overflow

- **Definition:** The Call Stack has a finite, limited memory size. If a function calls itself endlessly without a base/stopping condition (infinite recursion), execution contexts keep piling onto the stack until it overflows and crashes with a `RangeError`.

**Example:**

```javascript
function infiniteLoop() {
    infiniteLoop(); // Keeps pushing onto the stack without ever popping
}

infiniteLoop(); // RangeError: Maximum call stack size exceeded
```

- # Window Object in JavaScript

## Overview

- **Definition:** The `window` object is the topmost, global object in a web browser environment that represents the browser window/tab and stores information, properties, and APIs related to the browser.
- **Global Scope Attachment:** Global variables declared with `var` and global functions attach directly as properties and methods of the `window` object.

---

## Key Properties of `window`

### 1. Viewport Dimensions
- **`window.innerHeight`:** Returns the current interior height of the browser window's content area (in pixels).
- **`window.innerWidth`:** Returns the current interior width of the browser window's content area (in pixels).

### 2. Browser Storage
- **`window.localStorage`:** Used for storing key-value data **permanently** in the browser (persists even after the browser or tab is closed).
- **`window.sessionStorage`:** Used for storing key-value data **temporarily** in the browser (cleared once the browser tab/session is closed).

### 3. Location Information
- **`window.location`:** A property (object) containing details about the current page's URL, path, hostname, and protocol (`http:` / `https:`).

---

## Key Methods of `window`

### 1. Dialog / Popup Methods
- **`window.alert(message)`:** Displays a popup notification box with a message and an **OK** button.
- **`window.confirm(message)`:** Displays a confirmation dialog box with **OK** and **Cancel** buttons, returning `true` or `false`.
- **`window.prompt(message, defaultValue)`:** Displays a user-input dialog box, returning the entered value as a `String` or `null` if canceled.

### 2. Location Navigation Methods
- **`window.location.reload()`:** Reloads (refreshes) the entire current webpage.
- **`window.location.assign('url')`:** Navigates to and loads a new webpage at the specified URL.

**Example:**

```javascript
console.log(window.innerWidth, window.innerHeight);
console.log(window.location.href);

// Navigation methods
// window.location.reload();
// window.location.assign("https://www.example.com");
```

- # JavaScript Engine

## Overview

- **Definition:** A JavaScript Engine is a software component built into web browsers that parses, compiles, and executes JavaScript code line by line, one statement after another.
- **Browser-Specific JavaScript Engines:**
  - **Google Chrome:** V8 Engine
  - **Internet Explorer / Legacy Edge:** Chakra
  - **Safari:** JavaScriptCore (JSCore)
  - **Firefox:** SpiderMonkey

---

## How the JavaScript Engine Works

```mermaid
flowchart TD
    A["Source Code"] --> B["Parser<br/>(Breaks down / divides into small parts)"]
    B --> C["Lexical Analysis"]
    B --> D["Syntax Analysis"]
    C --> E["Tokens"]
    D --> F["Syntax Check"]
    F -->|Error| G["Stop Execution"]
    E --> H["AST (Abstract Syntax Tree)"]
    F --> H
    H --> I["Interpreter"]
    I <--> J["Compilation (JIT)<br/>Just-in-Time (V8 Engine)"]
    I --> K["Bytecode"]
    K --> L["Execute"]
    L --> M["Output (Call Stack & Console)"]
```
*Figure 1: JavaScript Engine Architecture and Execution Pipeline.*

### Step-by-Step Execution Flow

1. **Browser vs. Server Execution:**
   - The browser's built-in JavaScript engine/interpreter executes code on the **browser side**, whereas **Node.js** is required to execute JavaScript on the **server side**.
2. **Parser (Lexical & Syntax Analysis):**
   - The source code first enters the **Parser**, which breaks the code down into smaller pieces and performs two types of analysis:
     - **Lexical Analysis:** Identifies individual **tokens** (identifiers, keywords, operators, and literals).
     - **Syntax Analysis:** Validates the code's syntax. If any syntax error is found, execution stops immediately and throws an error.
3. **AST (Abstract Syntax Tree):**
   - **What is AST?** AST stands for **Abstract Syntax Tree**. It is a tree-like data structure generated after parsing that defines the hierarchical relationships between statements, tokens, and expressions.
4. **Interpreter, Bytecode & Just-In-Time (JIT) Compilation:**
   - After generating the AST, the **Interpreter** executes the code line by line from left to right and produces **bytecode**.
   - During execution, the engine performs **Just-In-Time (JIT) Compilation** (featured in the V8 engine) to optimize frequently run code paths for faster performance before final execution on the Call Stack.

- # Arrays in JavaScript

## Overview

- **Definition:** An Array is a **non-primitive data type** used to store an ordered collection of values enclosed within square brackets `[ ]` and separated by commas `,`.
- **Mutability:** Arrays are **mutable** in nature—their elements can be added, updated, or removed in place.
- **Zero-Based Indexing:** Each element is assigned a numeric index starting from `0` (left to right).
- **Types of Arrays:**
  1. **Homogeneous Array:** All elements share the exact same data type.
     ```javascript
     let a = [100, 200, 300]; // All elements are Number
     ```
  2. **Heterogeneous Array:** Elements contain mixed data types.
     ```javascript
     let b = [100, "Hello", true, false, null, undefined];
     ```

---

## Core Properties, Indexing & `delete` Operator

### 1. `length` Property
- Returns the total count of elements in the array.

```javascript
let arr = [10, 20, 30];
console.log(arr.length); // 3
```

### 2. Accessing & Updating Elements via Indexing
- Bracket notation (`arr[index]`) supports **non-negative index positions** only. Passing a negative index or an index out of range returns `undefined`.
- Assigning `arr[index] = value` updates the element if the index exists, or inserts a new element if it does not.

```javascript
let items = ["HTML", "CSS"];
console.log(items[0]);  // "HTML"
console.log(items[-1]); // undefined
items[2] = "JS";        // Inserts "JS" at index 2
```

### 3. `delete` Operator
- Deletes an element at a specific index **without removing the index slot**, creating an **empty hole** (`empty`) and leaving `arr.length` unchanged.

```javascript
let arr = [100, 200, 300, 400];
delete arr[1];
console.log(arr);        // [100, <1 empty item>, 300, 400]
console.log(arr.length); // 4 (Length is NOT modified)
```

---

## Ways to Create an Array

There are **3 ways** to create an array in JavaScript:

### 1. Array Literal
- Enclose comma-separated elements inside square brackets `[ ]`.

```javascript
let a = [100, "hello", true, false];
```

### 2. `new Array()` Constructor
- Uses the built-in `Array` constructor with the `new` keyword.
- **Single Integer Rule:** If **1 integer number** `n` is passed, it sets the **length** of the array (`[empty * n]`); otherwise, all passed arguments become the array's elements.

```javascript
let a = new Array(5);                  // [ <5 empty items> ] (length = 5)
let b = new Array("5");                // ["5"]
let c = new Array(10, "hello", true);  // [10, "hello", true]
```

### 3. `Array.of()` Static Method
- Creates a new array from the passed arguments regardless of whether a single number or multiple arguments are passed.

```javascript
let arr1 = Array.of(5);                 // [5]
let arr2 = Array.of(10, "hello", true); // [10, "hello", true]
```

---

## Array Static Method

*(Static methods are accessed directly using the `Array` class name rather than an array instance.)*

### `Array.isArray(value)`
- Checks whether `value` is a true JavaScript Array (since `typeof []` returns `"object"`). Returns `true` or `false`.

```javascript
console.log(Array.isArray([1, 2, 3])); // true
console.log(Array.isArray([]));        // true
console.log(Array.isArray({ a: 1 }));  // false
console.log(Array.isArray("hello"));   // false
console.log(Array.isArray(null));      // false
```

---

## Array Non-Static (Instance) Methods

### 1. `push()` and `unshift()` (Insert Elements — Mutating)
- Both insert one or more elements into the array, mutate the original array, and return the **new length** of the array.
- **`push(...items)`:** Inserts elements at the **end (last)**.
- **`unshift(...items)`:** Inserts elements at the **beginning (start)**.

```javascript
let fruits = ["Banana", "Mango"];

let len1 = fruits.push("Apple", "Orange");
console.log(fruits); // ["Banana", "Mango", "Apple", "Orange"]
console.log(len1);   // 4

let len2 = fruits.unshift("Grapes");
console.log(fruits); // ["Grapes", "Banana", "Mango", "Apple", "Orange"]
console.log(len2);   // 5
```

---

### 2. `pop()` and `shift()` (Remove Elements — Mutating)
- Both remove a single element without taking arguments, mutate the original array, and return the **removed element** (or `undefined` if the array is empty).
- **`pop()`:** Removes the **last** element.
- **`shift()`:** Removes the **first** element *(slower than `pop()` because remaining elements must shift indices)*.

```javascript
let colors = ["Red", "Green", "Blue", "Yellow"];

console.log(colors.pop());   // "Yellow" -> ["Red", "Green", "Blue"]
console.log(colors.shift()); // "Red"    -> ["Green", "Blue"]
```

---

### 3. `at(index)` (Non-Mutating)
- Returns the element at `index`, supporting both **positive** (from start) and **negative** (from end, e.g., `-1` for the last element) indices. Returns `undefined` if out of range.

```javascript
let items = ["HTML", "CSS", "JS", "React"];

console.log(items.at(0));   // "HTML"
console.log(items.at(-1));  // "React"
console.log(items.at(-2));  // "JS"
console.log(items.at(10));  // undefined
```

---

### 4. `slice(start, end)` (Extract Subarray — Non-Mutating)
- Extracts a shallow copy of elements starting at `start` (inclusive) up to `end` (exclusive) without modifying the original array. Supports negative indices.

```text
slice(start, end)
  │
  └──► Extracts a group of elements into a new array (end excluded)
```
*Figure 1: Behavior of `Array.prototype.slice()`.*

| Negative Index | `-3` | `-2` | `-1` |
| :--- | :---: | :---: | :---: |
| **Elements** | `100` | `"hello"` | `"Thane"` |
| **Positive Index** | `0` | `1` | `2` |

```javascript
let a = [100, "hello", "Thane"];

console.log(a.slice(-3));     // [100, "hello", "Thane"]
console.log(a.slice(-3, -1)); // [100, "hello"]
console.log(a.slice(0));      // [100, "hello", "Thane"]
console.log(a.slice(0, 2));   // [100, "hello"]
```

---

### 5. `concat(...items)` (Merge Arrays — Non-Mutating)
- Merges two or more arrays or standalone values into a **new combined array** without modifying the original arrays.

```javascript
let arr1 = [1, 2];
let arr2 = [3, 4];

let combined = arr1.concat(arr2, 5, 6);
console.log(combined); // [1, 2, 3, 4, 5, 6]
console.log(arr1);     // [1, 2] (Original unchanged)
```

---

### 6. `includes(searchElement, fromIndex)` (Non-Mutating)
- Checks whether `searchElement` is present using strict equality (`===`), returning `true` or `false`. Properly detects `NaN`.

```javascript
let techs = ["HTML", "CSS", "JS", "React"];

console.log(techs.includes("JS"));        // true
console.log(techs.includes("js"));        // false (case-sensitive)
console.log(techs.includes("HTML", 1));   // false (starts at index 1)
console.log([1, 2, NaN].includes(NaN));   // true
```

---

### 7. `indexOf(searchElement, fromIndex)` (Non-Mutating)
- Searches **left to right** using strict equality (`===`) and returns the index of the **first occurrence**, or `-1` if not found. Cannot detect `NaN`.

```javascript
let nums = [10, 20, 30, 20, 50];

console.log(nums.indexOf(20));      // 1
console.log(nums.indexOf(20, 2));   // 3
console.log(nums.indexOf(99));      // -1
console.log([1, NaN].indexOf(NaN)); // -1
```

---

### 8. `lastIndexOf(searchElement, fromIndex)` (Non-Mutating)
- Searches **right to left** using strict equality (`===`) and returns the index of the **last occurrence**, or `-1` if not found.

```javascript
let nums = [10, 20, 30, 20, 50];

console.log(nums.lastIndexOf(20));    // 3
console.log(nums.lastIndexOf(20, 2)); // 1
console.log(nums.lastIndexOf(99));    // -1
```

---

### 9. `reverse()` (Mutating)
- Reverses the order of elements **in place** and returns the mutated array. *(Non-mutating ES2023 alternative: `.toReversed()`).*

```javascript
let letters = ["a", "b", "c", "d"];
letters.reverse();
console.log(letters); // ["d", "c", "b", "a"]
```

---

### 10. `flat(depth)` (Non-Mutating)
- Flattens nested sub-arrays into a new 1D array up to the specified `depth` (defaults to `1`; pass `Infinity` to flatten all nested levels). Automatically removes empty holes in sparse arrays.

```javascript
let nested = [1, 2, [3, 4, [5, 6, [7, 8]]]];

console.log(nested.flat());         // [1, 2, 3, 4, [5, 6, [7, 8]]]
console.log(nested.flat(2));        // [1, 2, 3, 4, 5, 6, [7, 8]]
console.log(nested.flat(Infinity)); // [1, 2, 3, 4, 5, 6, 7, 8]
```

---

### 11. `splice(start, deleteCount, ...itemsToInsert)` (Mutating)
- Adds, removes, or replaces elements directly at `start` and returns a new array containing the deleted elements. Pass `deleteCount = 0` to insert without deleting. *(Non-mutating ES2023 alternative: `.toSpliced()`).*

```javascript
let months = ["Jan", "March", "April", "June"];

// 1. Insert only (deleteCount = 0)
months.splice(1, 0, "Feb");
console.log(months); // ["Jan", "Feb", "March", "April", "June"]

// 2. Replace 1 element at index 4
let removed1 = months.splice(4, 1, "May");
console.log(removed1); // ["June"]
console.log(months);   // ["Jan", "Feb", "March", "April", "May"]

// 3. Delete 2 elements starting at index 1
let removed2 = months.splice(1, 2);
console.log(removed2); // ["Feb", "March"]
console.log(months);   // ["Jan", "April", "May"]
```

---

### 12. `copyWithin(target, start, end)` (Mutating)
- Shallow-copies a sequence of elements from `start` up to `end` (exclusive) and pastes them at `target` within the same array, overwriting existing values without changing `arr.length`.

```javascript
let a = ["india", "russia", "uk", "pak", "nepal", "usa"];
console.log(a.copyWithin(3, 0, 2));
// Copies "india", "russia" and pastes starting at index 3:
// Output: ["india", "russia", "uk", "india", "russia", "usa"]
```

- # Array Higher-Order Methods in JavaScript

## Overview

Higher-order array methods accept a **callback function** as an argument to iterate over, transform, filter, test, aggregate, or sort array elements.

---

## 1. `forEach()`

- **Purpose:** Executes a provided callback function once for each element in ascending index order (ideal for side effects such as logging, DOM manipulation, or updating external variables).
- **Callback Parameters:** `(element, index, array)` *(index and array are optional)*.
- **Return Value:** Always returns `undefined` (cannot be chained with methods like `.filter()` or `.map()`).
- **Notes:** Does not mutate the array directly; `break` and `continue` cannot be used inside `forEach()`.

**Syntax:**

```javascript
variableName.forEach((element, index, array) => {
    // Block of code
});
```

**Examples:**

```javascript
let fruits = ["Apple", "Banana", "Mango"];

// 1. Basic iteration
fruits.forEach((fruit, index) => {
    console.log(`${index}: ${fruit}`);
});

// 2. Calculating a sum using an external variable
let numbers = [10, 20, 30];
let total = 0;
numbers.forEach(num => {
    total += num;
});
console.log(total); // 60

// 3. Return value is always undefined
let result = numbers.forEach(num => num * 2);
console.log(result); // undefined
```

---

## 2. `map()`

- **Purpose:** Transforms every element in an array by executing a callback function on each item and returns a **brand-new array of the exact same length**.
- **Callback Parameters:** `(element, index, array)` *(index and array are optional)*.
- **Return Value:** A new array containing the transformed values (does not mutate the original array).
- **Explicit Return Rule:** If curly braces `{ }` are used in the callback, you must include the `return` keyword; otherwise, the new array will contain `undefined`.

**Examples:**

```javascript
let numbers = [1, 2, 3, 4];

// 1. Double every number
let doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4] (Original unchanged)

// 2. Extracting properties from an array of objects
let users = [
    { id: 1, name: "Rahul", age: 24 },
    { id: 2, name: "Priya", age: 22 }
];
let names = users.map(user => user.name);
console.log(names);   // ["Rahul", "Priya"]
```

### `forEach()` vs. `map()` Side-by-Side Comparison

| Feature | `forEach()` | `map()` |
| :--- | :--- | :--- |
| **Return Value** | Always `undefined` | A new array containing transformed elements |
| **Primary Purpose** | Side effects (logging, saving to DB, updating external variables) | Data transformation (converting data from one shape/value to another) |
| **Method Chaining** | No (throws `TypeError` because it returns `undefined`) | Yes (can chain `.map().filter().reduce()`) |
| **Original Array** | Does not mutate on its own | Does not mutate (returns a new array) |

---

## 3. `filter()`

- **Purpose:** Creates a **brand-new array** containing only the elements that satisfy the condition (return a truthy value) in the provided predicate callback function.
- **Callback Parameters:** `(element, index, array)`
- **Return Value:** A new array with matching elements (returns `[]` if no elements pass; does not mutate original).

**Examples:**

```javascript
let numbers = [10, 25, 30, 45, 50];

// 1. Keep numbers greater than 25
let greaterThan25 = numbers.filter(num => num > 25);
console.log(greaterThan25); // [30, 45, 50]

// 2. Filter active users
let users = [
    { name: "Rahul", active: true },
    { name: "Priya", active: false },
    { name: "Amit", active: true }
];
let activeUsers = users.filter(user => user.active);
console.log(activeUsers);   // [{ name: "Rahul", active: true }, { name: "Amit", active: true }]

// 3. Remove falsy values
let mixed = [0, "Hello", "", null, 42, undefined];
console.log(mixed.filter(Boolean)); // ["Hello", 42]
```

---

## 4. `some()`

- **Purpose:** Tests whether **at least one** element in the array satisfies the callback condition, returning `true` or `false`.
- **Short-Circuit Behavior:** Stops immediately and returns `true` on the first matching element; returns `false` if none match (or on an empty array `[]`).

**Examples:**

```javascript
let numbers = [4, 7, 12, 9];

console.log(numbers.some(num => num > 10)); // true (stops at 12)
console.log(numbers.some(num => num < 0));  // false
```

---

## 5. `every()`

- **Purpose:** Tests whether **all** elements in the array satisfy the callback condition, returning `true` only if every element passes and `false` otherwise.
- **Short-Circuit Behavior:** Stops immediately and returns `false` on the first failing element. *(Returns `true` on an empty array `[]`)*.

**Examples:**

```javascript
let scores = [45, 60, 80, 95];

console.log(scores.every(score => score >= 35)); // true
console.log(scores.every(score => score > 50));  // false (stops at 45)
```

---

## 6. `reduce()`

- **Purpose:** Processes elements from **left to right** using a reducer callback function to boil the entire array down into a single output value.
- **Arguments:**
  1. `callback(accumulator, element, index, array)`
     - **`accumulator` (`acc`):** Holds the running accumulated result returned from the previous iteration.
     - **`element` (`ele`):** Current array element being processed.
  2. `initialValue` *(optional; if omitted, `acc` starts as `array[0]` and iteration begins at index `1`)*.

**Syntax:**

```javascript
variableName.reduce((acc, ele, index, array) => {
    // Return updated accumulator
}, initialValue);
```

### Example 1: `reduce()` Without `initialValue`

```javascript
let a = [10, 20, 30, 40, 50];
let r = a.reduce((acc, ele) => {
    return acc + ele;
});
console.log(r); // 150
```

| Step | `acc` | `ele` | Returned Result (`r`) |
| :---: | :---: | :---: | :---: |
| 1 | `10` | `20` | `30` |
| 2 | `30` | `30` | `60` |
| 3 | `60` | `40` | `100` |
| 4 | `100` | `50` | `150` |

### Example 2: `reduce()` With `initialValue = 5`

```javascript
let a = [10, 20, 30, 40, 50];
let r = a.reduce((acc, ele) => {
    return acc + ele;
}, 5);
console.log(r); // 155
```

| Step | `acc` | `ele` | Returned Result (`r`) |
| :---: | :---: | :---: | :---: |
| 1 | `5` | `10` | `15` |
| 2 | `15` | `20` | `35` |
| 3 | `35` | `30` | `65` |
| 4 | `65` | `40` | `105` |
| 5 | `105` | `50` | `155` |

---

## 7. `reduceRight()`

- **Purpose:** Works identically to `reduce()`, except it processes the array from **right to left** (from the last element down to index `0`).

**Examples:**

```javascript
let letters = ["a", "b", "c", "d"];
let reversedWord = letters.reduceRight((acc, curr) => acc + curr, "");
console.log(reversedWord); // "dcba"

let nums = [10, 5, 2];
console.log(nums.reduce((acc, curr) => acc - curr));      // (10 - 5) - 2 = 3
console.log(nums.reduceRight((acc, curr) => acc - curr)); // (2 - 5) - 10 = -13
```

---

## 8. `sort()`

- **Purpose:** Sorts array elements **in place** (mutates the original array) and returns the sorted array. *(Non-mutating ES2023 alternative: `.toSorted()`).*
- **Default Behavior (ASCII / UTF-16 Values):** Converts elements to strings and sorts by character codes:
  - `(0–9)` $
ightarrow$ `48–57`
  - `(A–Z)` $
ightarrow$ `65–90`
  - `(a–z)` $
ightarrow$ `97–122`
- **Numeric Comparison Function:** Because string sorting places `"100"` before `"25"`, sorting numbers requires a compare callback `(a, b) => ...`:
  - **Ascending Order:** `variableName.sort((a, b) => a - b)`
  - **Descending Order:** `variableName.sort((a, b) => b - a)`

**Examples:**

```javascript
// 1. Sorting strings
let names = ["Rahul", "Amit", "Priya", "Zoya"];
names.sort();
console.log(names); // ["Amit", "Priya", "Rahul", "Zoya"]

// 2. Sorting numbers properly
let nums = [100, 25, 40, 5];
nums.sort((a, b) => a - b); // Ascending
console.log(nums); // [5, 25, 40, 100]

nums.sort((a, b) => b - a); // Descending
console.log(nums); // [100, 40, 25, 5]

// 3. Sorting an array of objects by property
let users = [
    { name: "Rahul", age: 28 },
    { name: "Priya", age: 22 },
    { name: "Amit", age: 25 }
];
users.sort((a, b) => a.age - b.age);
console.log(users); // Priya (22), Amit (25), Rahul (28)
```

- # Strings and String Methods in JavaScript

## Overview

- **Definition:** A String is an ordered collection of characters enclosed within single quotes (`' '`), double quotes (`" "`), or backticks (`` ` ` ``), stored in contiguous memory locations.
- **Zero-Based Indexing & `length`:** Each character is assigned an index starting from `0` (left to right). The `.length` property returns the total count of characters in the string.
- **Immutability:** Strings in JavaScript are **immutable**—no string method modifies the original string; instead, every method returns a brand-new string, boolean, or number.
- **Template Literals (Backticks):** Enable **string interpolation** (`${expression}`) to embed variables, evaluate expressions, invoke functions, and write multi-line strings cleanly.

```javascript
let name = "Sahil";
console.log(`Hello, ${name.toUpperCase()}! 2 + 2 = ${2 + 2}`);
// Output: "Hello, SAHIL! 2 + 2 = 4"
```

---

## String Methods Reference

### 1. `toUpperCase()`
- Converts every character in the string to **UPPERCASE** and returns a new string without modifying the original.

```javascript
let text = "hello world";
console.log(text.toUpperCase()); // "HELLO WORLD"
console.log(text);               // "hello world" (original unchanged)
```

---

### 2. `toLowerCase()`
- Converts every character in the string to **lowercase** and returns a new string (commonly used for case-insensitive comparisons).

```javascript
let email = "Rahul.Sharma@GMAIL.com";
console.log(email.toLowerCase()); // "rahul.sharma@gmail.com"
```

---

### 3. `includes(searchString, position)`
- Checks whether a substring exists inside a string (case-sensitive), returning `true` or `false`.
- `position` *(optional)*: Index to start searching from (defaults to `0`).

```javascript
let msg = "JavaScript is awesome";

console.log(msg.includes("Script"));  // true
console.log(msg.includes("script"));  // false (case-sensitive)
console.log(msg.includes("Java", 5)); // false (starts checking from index 5)
```

---

### 4. `trim()`, `trimStart()`, and `trimEnd()`
- **`trim()`:** Removes whitespace (spaces, tabs, newlines) from both the beginning and the end of a string (does not remove spaces between words).
- **`trimStart()`:** Removes leading whitespace only.
- **`trimEnd()`:** Removes trailing whitespace only.

```javascript
let input = "   Hello   World!   ";

console.log(input.trim());      // "Hello   World!"
console.log(input.trimStart()); // "Hello   World!   "
console.log(input.trimEnd());   // "   Hello   World!"
```

---

### 5. `indexOf(searchValue, fromIndex)`
- Searches **left to right** (case-sensitive) and returns the index of the **first occurrence** of a substring, or `-1` if not found.

```javascript
let str = "banana";

console.log(str.indexOf("a"));    // 1  (first 'a' is at index 1)
console.log(str.indexOf("a", 2)); // 3  (starts searching from index 2)
console.log(str.indexOf("na"));   // 2
console.log(str.indexOf("z"));    // -1 (not found)
```

---

### 6. `lastIndexOf(searchValue, fromIndex)`
- Searches **right to left** (backward, case-sensitive) and returns the index of the **last occurrence** of a substring, or `-1` if not found.

```javascript
let text = "banana";

console.log(text.lastIndexOf("a"));    // 5  (last 'a' is at index 5)
console.log(text.lastIndexOf("a", 4)); // 3  (searches backward from index 4)
console.log(text.lastIndexOf("na"));   // 4
console.log(text.lastIndexOf("z"));    // -1 (not found)
```

---

### 7. `charAt(index)`
- Returns the single character at the specified `index`.
- If the index is negative or out of range (`>= str.length`), it returns an **empty string `""`**.

```javascript
let word = "JavaScript";

console.log(word.charAt(0));  // "J"
console.log(word.charAt(4));  // "S"
console.log(word.charAt(50)); // "" (out of range)
console.log(word.charAt(-1)); // "" (negative index not supported)
```

---

### 8. `charCodeAt(index)`
- Returns an integer between `0` and `65535` representing the UTF-16 / ASCII character code at `index`.
- Returns `NaN` if the index is negative or out of range.

```javascript
let letters = "ABCabc";

console.log(letters.charCodeAt(0));  // 65 ('A')
console.log(letters.charCodeAt(1));  // 66 ('B')
console.log(letters.charCodeAt(3));  // 97 ('a')
console.log(letters.charCodeAt(20)); // NaN (out of range)
```

---

### 9. `replace(pattern, replacement)`
- Searches for a substring (or Regular Expression) and returns a new string with **only the first match replaced**. *(Use regex `/word/gi` for global case-insensitive replacement).*

```javascript
let msg = "I love cats. Cats are great, and cats are cute.";

console.log(msg.replace("cats", "dogs"));
// Output: "I love dogs. Cats are great, and cats are cute."

console.log(msg.replace(/cats/gi, "dogs"));
// Output: "I love dogs. dogs are great, and dogs are cute."
```

---

### 10. `replaceAll(pattern, replacement)`
- Introduced in **ES2021**, returns a new string with **all matching occurrences** replaced. *(If passing a RegExp, it must include the global `g` flag, otherwise a `TypeError` is thrown).*

```javascript
let sentence = "apple, banana, apple, orange, apple";

console.log(sentence.replaceAll("apple", "mango"));
// Output: "mango, banana, mango, orange, mango"
```

---

### 11. `concat(str1, str2, ...)`
- Joins two or more strings together and returns a brand-new combined string without modifying the originals.

```javascript
let first = "Hello";
let second = "World";

console.log(first.concat(" ", second, "!")); // "Hello World!"
console.log(first);                          // "Hello" (original unchanged)
```

---

### 12. `slice(startIndex, endIndex)` vs. `13. substring(startIndex, endIndex)`

Both extract characters from `startIndex` (inclusive) up to `endIndex` (exclusive) and return a new string, with two critical differences:

| Feature | `slice(startIndex, endIndex)` | `substring(startIndex, endIndex)` |
| :--- | :--- | :--- |
| **Negative Indices** | Supported (counts backward from end, e.g., `-1`) | Not supported (negative or `NaN` values become `0`) |
| **If `startIndex > endIndex`** | Returns empty string `""` | Automatically swaps `startIndex` and `endIndex` |

```javascript
let text = "JavaScript";

// slice()
console.log(text.slice(0, 4));      // "Java"
console.log(text.slice(4));         // "Script"
console.log(text.slice(-6));        // "Script"
console.log(text.slice(-6, -3));    // "Scr"
console.log(text.slice(4, 0));      // ""

// substring()
console.log(text.substring(0, 4));  // "Java"
console.log(text.substring(4, 0));  // "Java" (swaps 4 and 0 automatically)
console.log(text.substring(-3, 4)); // "Java" (-3 treated as 0)
```

---

### 14. `split(separator, limit)` (String $
ightarrow$ Array) & `15. join(separator)` (Array $
ightarrow$ String)

- **`split(separator, limit)`:** Divides a **String** into an **Array** of substrings based on `separator`.
- **`join(separator)`:** Array method that joins all elements of an **Array** into a single **String** separated by `separator` (defaults to `","` if omitted).

```javascript
// split()
let sentence = "HTML,CSS,JS,React";
console.log(sentence.split(","));           // ["HTML", "CSS", "JS", "React"]
console.log(sentence.split(",", 2));        // ["HTML", "CSS"]
console.log("Hello".split(""));             // ["H", "e", "l", "l", "o"]
console.log("Learn JS Today".split(" "));   // ["Learn", "JS", "Today"]

// join()
let words = ["Learn", "JS", "Today"];
console.log(words.join());                  // "Learn,JS,Today"
console.log(words.join(" "));               // "Learn JS Today"
console.log(words.join("-"));               // "Learn-JS-Today"

// Classic Combo: Reversing a String
let reversed = "hello".split("").reverse().join("");
console.log(reversed);                      // "olleh"
```

- # Objects and Object Methods in JavaScript

## Overview

- **Definition:** An Object is a **non-primitive data type** used to store a collection of values in **key-value pairs** enclosed within curly braces `{ }`, and it is **mutable** in nature.
- **Properties:** A key-value pair inside an object is called a **property**.
- **Key & Value Rules:** Keys must be unique (stored as strings or Symbols), while values can be of any data type (including functions, which are called **methods**).

**Syntax:**

```javascript
let obj = {
    key1: value1,
    key2: value2,
    key3: value3
};
```

---

## Accessing, Inserting, Updating & Deleting Properties

### 1. Accessing Property Values
There are **2 ways** to access values from an object:
- **Dot Notation:** Used when the exact property key is known.
  ```javascript
  ObjectName.keyname;
  ```
- **Bracket Notation:** Used for accessing keys dynamically (using variables) or when keys are passed as strings.
  ```javascript
  ObjectName["keyname"];
  ```

### 2. Inserting & Updating Properties
- Assigning to a property checks whether `keyName` exists: if present, it **updates** the value; if not present, it **inserts** the new property.
  ```javascript
  ObjectName.keyName = value;
  // OR
  ObjectName["keyName"] = value;
  ```

### 3. Deleting Properties (`delete` Operator)
- Removes a property from the object.
  ```javascript
  delete objectName.keyname;
  ```

### 4. Iterating Keys (`for...in` Loop)
- Used for iterating over and accessing all enumerable keys from an object.

```javascript
for (let variablename in objectname) {
    // Block of code (access value via objectname[variablename])
}
```

---

## Built-In Object Methods

### 1. `Object.keys(objectname)`
- Returns an array containing all enumerable **keys** of `objectname`.

### 2. `Object.values(objectname)`
- Returns an array containing all **values** of `objectname`.

### 3. `Object.entries(objectname)`
- Returns a **2D array** containing `[key, value]` pairs from `objectname`.

### 4. `Object.seal(objectname)`
- Seals the object: prevents inserting new properties and prevents deleting existing properties, **but allows updating** existing property values.

### 5. `Object.isSealed(objectname)`
- Checks whether the object is sealed, returning `true` or `false`.

### 6. `Object.freeze(objectname)`
- Freezes the object: prevents inserting new properties, deleting existing properties, **and updating** existing properties.

### 7. `Object.isFrozen(objectname)`
- Checks whether the object is frozen, returning `true` or `false`.

### 8. `Object.assign(target, ...sources)`
- Merges one or more source objects into a `target` object and returns the modified `target` object.

```javascript
let user = { name: "Sahil", city: "Thane" };

console.log(Object.keys(user));    // ["name", "city"]
console.log(Object.values(user));  // ["Sahil", "Thane"]
console.log(Object.entries(user)); // [["name", "Sahil"], ["city", "Thane"]]

let merged = Object.assign({}, user, { role: "Developer" });
console.log(merged);               // { name: "Sahil", city: "Thane", role: "Developer" }
```

### `Object.seal()` vs. `Object.freeze()` Comparison

| Operation | Normal Object | `Object.seal()` | `Object.freeze()` |
| :--- | :---: | :---: | :---: |
| **Read Properties** | Allowed | Allowed | Allowed |
| **Update Existing Properties** | Allowed | **Allowed** | Not Allowed |
| **Insert New Properties** | Allowed | Not Allowed | Not Allowed |
| **Delete Existing Properties** | Allowed | Not Allowed | Not Allowed |

---

## Rest Parameter (`...`)

- Must be prefixed with `...` and **must always be the last parameter** in the function parameter list.
- Collects all remaining indefinite arguments passed to a function and returns them as a real **Array**.

```javascript
function sayHello(a, ...b) {
    console.log(a); // 100
    console.log(b); // [200, "hello", true]
    return "done";
}

console.log(sayHello(100, 200, "hello", true));
```

---

## 4 Ways to Create an Object

### 1. Object Literal
- Directly pass key-value pairs enclosed within curly braces `{ }`.

```javascript
let person = {
    name: "Sahil",
    city: "Thane"
};
```

---

### 2. Classes and `constructor` (ES6)
- **Class:** A blueprint used to create multiple objects (`class ClassName { }`).
- Inside a class, you can define **properties** and **methods**, but you cannot declare standalone variables (`let`/`const`/`var`).
- **Constructor:** A special method inside a class (only one `constructor` is allowed per class) invoked automatically when creating an instance with the `new` keyword.
- Inside the constructor, `this` refers to the newly created object instance. Parameters initialize object keys (defaulting to `undefined` if no arguments are passed).

```javascript
class Student {
    // Property
    school = "New English School";

    // Constructor
    constructor(rollno, name, city) {
        this.rollno = rollno;
        this.name = name;
        this.city = city;
    }

    // Method
    getDetails() {
        console.log("hello");
        return 10000;
    }
}

let std1 = new Student(49, "riya", "thane");
console.log(std1);
```

---

### 3. Constructor Function
- A regular function invoked with the `new` keyword to initialize properties on `this`—works similarly to ES6 classes with function syntax.

```javascript
function Employee(empid, ename, deptno) {
    this.empid = empid;
    this.ename = ename;
    this.deptno = deptno;
}

let e1 = new Employee(101, "Motty", "CS");
console.log(e1);
```

---

### 4. `new Object()` Constructor
- `Object` is a built-in class; invoking `new Object()` creates and returns an empty object `{ }` by default (or wraps an argument if passed).

```javascript
let o = new Object();
o.name1 = "Sahil";
o["city"] = "Thane";
console.log(o); // { name1: "Sahil", city: "Thane" }
```

- # Local Storage and Session Storage (Web Storage API)

## Overview

- **Definition:** Browser-based client-side storage options (`window.localStorage` and `window.sessionStorage`) used to store data in the form of **key-value pairs**.
- **Data Type Constraint:** Both keys and values **must be strings**. *(Note: Objects or arrays must be converted using `JSON.stringify()` before storing and `JSON.parse()` when retrieving).*
- **Storage Capacity:** Typically supports **2 MB to 10 MB** per origin in `localStorage`, depending on the browser.
- **Window Properties:** `window.localStorage` and `window.sessionStorage` return a `Storage` object containing stored entries and a `.length` property.

> [!NOTE]
> **Persistence:** `localStorage` is **permanent storage** (persists across browser restarts and tab closures until explicitly deleted), whereas `sessionStorage` is **temporary storage** (cleared automatically when the browser tab/session ends).

---

## Core Storage Methods (Shared by Both)

### 1. `setItem(key, value)`
- Adds a new key-value pair to `localStorage` or `sessionStorage`, or updates the value if the key already exists.
- Accepts **2 string arguments**: `(key, value)`.

### 2. `getItem(key)`
- Retrieves the value associated with the passed `key` argument.
- Returns `null` if the key does not exist in storage *(note: standard Web Storage returns `null` rather than `undefined`)*.

### 3. `removeItem(key)`
- Removes a single key-value pair matching the passed `key` argument from storage.

### 4. `clear()`
- Deletes **all** stored key-value pairs from `localStorage` or `sessionStorage` for the current origin.

---

## Code Examples

```javascript
// 1. Storing string data
localStorage.setItem("username", "Sahil");
sessionStorage.setItem("theme", "dark");

// 2. Retrieving data
console.log(localStorage.getItem("username")); // "Sahil"
console.log(localStorage.getItem("missing"));  // null

// 3. Storing & retrieving objects/arrays with JSON
const user = { id: 101, city: "Thane" };
localStorage.setItem("user", JSON.stringify(user));
const parsedUser = JSON.parse(localStorage.getItem("user"));
console.log(parsedUser.city); // "Thane"

// 4. Removing a single item
localStorage.removeItem("username");

// 5. Clearing all items
sessionStorage.clear();
```

---

## Local Storage vs. Session Storage Comparison

| Feature | `localStorage` | `sessionStorage` |
| :--- | :--- | :--- |
| **Persistence** | **Permanent** (remains until explicitly cleared) | **Temporary** (cleared when the browser tab/session closes) |
| **Tab Scope** | Shared across all tabs/windows of the same origin | Isolated strictly to the individual browser tab |
| **Data Format** | Key-value pairs (`String` only) | Key-value pairs (`String` only) |

- # Math Object in JavaScript

## Overview

- **Definition:** `Math` is a built-in static object used for performing mathematical operations strictly on `Number` values.
- **No Constructor:** `Math` has **no constructor** (you cannot use `new Math()`). All properties and methods are accessed directly on the `Math` object itself.

**Syntax:**

```javascript
Math.propertyName;
Math.methodName(argument);
```

---

## Properties (Constants) of `Math`

### 1. `Math.PI`
- Returns the mathematical constant $\pi$ ($\approx 3.14159$).

### 2. `Math.SQRT2`
- Returns the square root of `2` ($\approx 1.4142$).

### 3. `Math.SQRT1_2`
- Returns the square root of `1/2` ($\approx 0.7071$).

```javascript
console.log(Math.PI);      // 3.141592653589793
console.log(Math.SQRT2);   // 1.4142135623730951
console.log(Math.SQRT1_2); // 0.7071067811865476
```

---

## Methods of `Math`

### 1. `Math.round(x)`
- Rounds `x` to the nearest integer by checking the first digit after the decimal point: if it is `5` or greater, it rounds up; otherwise, it rounds down.

```javascript
console.log(Math.round(4.5)); // 5
console.log(Math.round(4.4)); // 4
```

### 2. `Math.ceil(x)`
- Always rounds **up** to the next larger integer.

```javascript
console.log(Math.ceil(4.1));  // 5
console.log(Math.ceil(-4.9)); // -4
```

### 3. `Math.floor(x)`
- Always rounds **down** to the next smaller integer.

```javascript
console.log(Math.floor(10.9));  // 10
console.log(Math.floor(-10.1)); // -11
console.log(Math.floor(4.9));   // 4
```

### 4. `Math.trunc(x)`
- Strips away the decimal part completely and returns only the integer portion.

```javascript
console.log(Math.trunc(4.9));  // 4
console.log(Math.trunc(-4.9)); // -4
```

### Rounding Methods Comparison

| Input | `Math.round()` | `Math.ceil()` | `Math.floor()` | `Math.trunc()` |
| :---: | :---: | :---: | :---: | :---: |
| `4.9` | `5` | `5` | `4` | `4` |
| `4.1` | `4` | `5` | `4` | `4` |
| `-10.1` | `-10` | `-10` | `-11` | `-10` |

---

### 5. `Math.min(...values)`
- Accepts multiple numeric arguments and returns the **smallest (minimum)** number.
- If no arguments are passed, it returns `Infinity` *(because nothing is smaller than `Infinity`)*.

```javascript
console.log(Math.min(10, 5, 25, -3)); // -3
console.log(Math.min());              // Infinity
```

### 6. `Math.max(...values)`
- Accepts multiple numeric arguments and returns the **largest (maximum)** number.
- If no arguments are passed, it returns `-Infinity` *(because nothing is greater than `-Infinity`)*.

```javascript
console.log(Math.max(10, 5, 25, -3)); // 25
console.log(Math.max());              // -Infinity
```

---

### 7. `Math.sqrt(x)`
- Accepts one argument and returns the **square root** of `x`.

```javascript
console.log(Math.sqrt(25)); // 5
console.log(Math.sqrt(64)); // 8
```

### 8. `Math.cbrt(x)`
- Accepts one argument and returns the **cube root** of `x`.

```javascript
console.log(Math.cbrt(27)); // 3
console.log(Math.cbrt(64)); // 4
```

### 9. `Math.pow(x, y)`
- Returns the value of base $x$ raised to the exponent $y$ ($x^y$).

```javascript
console.log(Math.pow(2, 3)); // 8 (2^3)
```

### 10. `Math.abs(x)`
- Returns the **absolute (non-negative)** value of `x`.

```javascript
console.log(Math.abs(-10.1)); // 10.1
console.log(Math.abs(-12));   // 12
```

---

### 11. `Math.random()`
- Returns a pseudo-random floating-point number between `0` (inclusive) and `1` (exclusive).

```javascript
// 1. Random single-digit integer from 0 to 9
console.log(Math.floor(Math.random() * 10));

// 2. Random integer from 1 to 10
console.log(Math.floor(Math.random() * 10) + 1);
```

- # Destructuring in JavaScript

## Overview

- **Definition:** Destructuring (introduced in ES6) is a concise syntax used to unpack values from **Arrays** or properties from **Objects** and store them directly into distinct variables or identifiers.
- **Types of Destructuring:**
  1. **Array Destructuring**
  2. **Object Destructuring**

---

## 1. Array Destructuring

- **Order / Sequence Matters:** Array destructuring is **positional**—values are assigned strictly in order (the first element goes into the first variable, the second into the second, and so on).
- **Skipping Elements:** You can skip unwanted elements by leaving empty slots separated by commas (e.g., `let [first, , third] = arr`).
- **Rest Operator (`...`):** Used to collect all remaining elements into a **new Array**. It must be prefixed with `...` and **must always be the last element** in the destructuring pattern.

### Example

```javascript
let arr = ["hello", "welcome", 100, "thane", "mulund", null, "heyyy"];

let [a, b, c, ...d] = arr;

console.log(a); // "hello"
console.log(b); // "welcome"
console.log(c); // 100
console.log(d); // ["thane", "mulund", null, "heyyy"]
```

---

## 2. Object Destructuring

- **Key Matching (Order Does Not Matter):** Because objects are unordered collections of key-value pairs, object destructuring does **not** depend on sequence—instead, the variable identifier **must match the exact key name** in the object.
- **Aliases (Renaming Variables):** You can assign an extracted property to a different variable name using a colon (`:`) alias.
- **Rest Operator (`...`):** Collects all remaining unextracted key-value pairs into a **new Object** (must be placed last).

### Syntax

```javascript
// Basic destructuring (identifier matches key name)
let { key1, key2 } = objectname;

// Destructuring with Alias (renaming identifier)
let { keyname: newIdentifier } = objectname;
```

### Example

```javascript
let student = {
    name: "Sahil",
    age: 22,
    city: "Thane",
    course: "JavaScript"
};

// Order doesn't matter; 'city' is aliased to 'location', and '...rest' collects remaining properties
let { city: location, name, ...restDetails } = student;

console.log(name);        // "Sahil"
console.log(location);    // "Thane"
console.log(restDetails); // { age: 22, course: "JavaScript" }
```

---

## Array Destructuring vs. Object Destructuring Comparison

| Feature | Array Destructuring | Object Destructuring |
| :--- | :--- | :--- |
| **Syntax Brackets** | Square brackets `[ ]` | Curly braces `{ }` |
| **Matching Rule** | **Positional** (strictly follows index order) | **Name-based** (identifier must match property key; order doesn't matter) |
| **Renaming Variables** | Any variable name can be chosen directly | Requires an alias (`{ originalKey: newName }`) |
| **Rest Operator (`...`)** | Returns a new **Array** of remaining elements | Returns a new **Object** of remaining key-value pairs |

- # Date Object in JavaScript

## Overview

- **Definition:** The `Date` object is a built-in JavaScript object used for retrieving, formatting, and modifying dates and times.
- **Instantiation (`new` Keyword):** You must use the `new` keyword to invoke the `Date` constructor and create a `Date` instance (`new Date()`). Calling `Date()` without `new` returns a plain string instead of a `Date` object.

---

## Creating a `Date` Instance

### 1. `new Date()`
- Creates a `Date` object initialized with the **current local date and time**.

```javascript
let now = new Date();
console.log(now); // Current date & time object
```

---

## Getter Methods (Retrieving Date & Time Components)

| Method | Description | Return Range / Format |
| :--- | :--- | :--- |
| **`getFullYear()`** | Retrieves the 4-digit year | e.g., `2026` |
| **`getMonth()`** | Retrieves the zero-based month index | `0` (January) to `11` (December) |
| **`getDate()`** | Retrieves the day of the month | `1` to `31` |
| **`getDay()`** | Retrieves the zero-based day of the week | `0` (Sunday) to `6` (Saturday) |
| **`getHours()`** | Retrieves the hour (24-hour clock) | `0` to `23` |
| **`getMinutes()`** | Retrieves the minutes | `0` to `59` |
| **`getSeconds()`** | Retrieves the seconds | `0` to `59` |
| **`getMilliseconds()`** | Retrieves the milliseconds | `0` to `999` |

```javascript
let today = new Date();

console.log(today.getFullYear());     // e.g., 2026
console.log(today.getMonth());        // 0–11 (0 = Jan, 11 = Dec)
console.log(today.getDate());         // 1–31
console.log(today.getDay());          // 0–6 (0 = Sun, 6 = Sat)
console.log(today.getHours());        // 0–23
console.log(today.getMinutes());      // 0–59
console.log(today.getSeconds());      // 0–59
console.log(today.getMilliseconds()); // 0–999
```

---

## Setter Methods (Modifying Date & Time Components)

*(All setter methods mutate the `Date` instance directly and return the updated timestamp in milliseconds.)*

| Method | Description | Accepted Range |
| :--- | :--- | :--- |
| **`setFullYear(year)`** | Sets the 4-digit year | e.g., `2027` |
| **`setMonth(month)`** | Sets the zero-based month | `0` (January) to `11` (December) |
| **`setDate(day)`** | Sets the day of the month | `1` to `31` |
| **`setHours(hours)`** | Sets the hours (24-hour clock) | `0` to `23` |
| **`setMinutes(mins)`** | Sets the minutes | `0` to `59` |
| **`setSeconds(secs)`** | Sets the seconds | `0` to `59` |
| **`setMilliseconds(ms)`** | Sets the milliseconds | `0` to `999` |

*(Note: There is no `setDay()` method because the day of the week is calculated automatically from the year, month, and date.)*

```javascript
let customDate = new Date();

customDate.setFullYear(2027);
customDate.setMonth(0);        // January
customDate.setDate(15);
customDate.setHours(10);
customDate.setMinutes(30);
customDate.setSeconds(0);
customDate.setMilliseconds(500);

console.log(customDate);
```

- # JavaScript Modules (ES6)

## Overview

- **Definition:** Modules allow you to split code into separate JavaScript files and transfer data (variables, functions, objects, classes, or any data type) from one file to another.
- **HTML Requirement:** To use ES6 `import` and `export` statements in the browser, you must include `type="module"` on the `<script>` tag in your HTML file.

### HTML Setup Syntax

```html
<script src="filename.js" type="module"></script>
```

- **Types of Exports:**
  1. **Named Export**
  2. **Default Export**

---

## 1. Named Export

- **Multiple Exports Allowed:** Used to export **multiple** values from a single file based on their exact identifier names.
- **Matching Names & Aliases:** When importing, the identifier names must match the exported names inside curly braces `{ }`, unless you rename them using an alias (`as` keyword) on either the export side or the import side.

### Exporting Syntax

```javascript
// Inline named export
export let a = 100;
export function greet() {
    console.log("Hello from module!");
}

// Or export multiple items at once (with optional alias)
let city = "Thane";
export { city as userCity };
```

### Importing Syntax

```javascript
// Standard named import
import { a, greet } from "./filename.js";

// Named import with alias ('as' keyword)
import { a as count, userCity } from "./filename.js";
```

---

## 2. Default Export

- **Single Export Only:** A file can have **only one** `default` export, which is typically placed at the bottom of the file.
- **Flexible Import Naming:** When importing a default export, do **not** use curly braces `{ }`, and you can assign **any identifier name** you choose.

### Exporting Syntax

```javascript
let data = { name: "Sahil", course: "JavaScript" };

export default data;
```

### Importing Syntax

```javascript
// Can be imported using any variable name without curly braces
import userData from "./filename.js";
```

---

## Named Export vs. Default Export Comparison

| Feature | Named Export | Default Export |
| :--- | :--- | :--- |
| **Exports per File** | Multiple | **Only One** per file |
| **Export Syntax** | `export let x = 10;` or `export { x };` | `export default x;` |
| **Import Syntax** | `import { x } from "./file.js";` *(requires `{ }`)* | `import anyName from "./file.js";` *(no `{ }`)* |
| **Identifier Name** | Must match exported name (or use `as` alias) | Can be imported with **any** identifier name |

- # Shallow Copy vs. Deep Copy in JavaScript

> [!NOTE] Visualization Tool
> Use **Python Tutor (JavaScript Tutor)** (`pythontutor.com`) to visually inspect heap memory references for shallow vs. deep copies.

---

## 1. Reference Copy vs. Shallow Copy vs. Deep Copy Overview

- **Reference Copy (`let copy = obj`):** Copies only the memory address (pointer) of the original object. Both variables point to the exact same object in heap memory—changing any top-level or nested property modifies both.
- **Shallow Copy:** Copies only the **top-most level** properties into a new memory location, while **nested objects/arrays still share the same memory reference**. Modifying a nested property in the copy also modifies the original (and vice versa).
- **Deep Copy:** Recursively copies **every level** (both top-level and all nested objects/arrays) into completely independent memory locations. Modifying anything in the copied object never affects the original.

---

## 2. Shallow Copy

### Ways to Create a Shallow Copy
1. **Spread Operator (`...`):** `let shallowCopy = { ...obj };`
2. **`Object.assign()`:** `let shallowCopy = Object.assign({}, obj);`

### Example

```javascript
let obj = {
    name: "King",
    age: 1000,
    address: {
        city: "thane",
        pincode: 400605
    }
};

let shallowCopy = Object.assign({}, obj);
// Or: let shallowCopy = { ...obj };

// 1. Modifying top-level property -> Only affects shallowCopy
shallowCopy.name = "steve";
console.log(shallowCopy.name); // "steve"
console.log(obj.name);         // "King" (Unchanged)

// 2. Modifying nested property -> Affects BOTH objects!
shallowCopy.address.city = "Mulund";
console.log(shallowCopy.address.city); // "Mulund"
console.log(obj.address.city);         // "Mulund" (Mutated!)
```

---
## 3. Deep Copy

### Ways to Create a Deep Copy
1. **`JSON.parse(JSON.stringify(obj))`:**
   - `JSON.stringify()` converts the entire object into a JSON string.
   - `JSON.parse()` parses that string back into a brand-new object with separate memory references at all levels.
   - *(Caveat: Drops functions, `undefined`, `Symbol`, and converts `Date` objects into strings).*
2. **`structuredClone(obj)`:**
   - Modern built-in global function that takes one argument (`obj`) and creates a true deep clone, preserving `Date`, `Map`, `Set`, `Array`, and nested objects cleanly.

### Example

```javascript
let obj = {
    name: "King",
    age: 1000,
    address: {
        city: "thane",
        pincode: 400605
    }
};

let deepCopy = JSON.parse(JSON.stringify(obj));
// Or: let deepCopy = structuredClone(obj);

deepCopy.address.city = "Nahur";
console.log(obj.address.city);      // "thane" (Original stays intact!)
console.log(deepCopy.address.city); // "Nahur"
```

---

## Comparison Table

| Copy Type | Syntax | Top-Level Properties | Nested Objects / Arrays |
| :--- | :--- | :--- | :--- |
| **Reference Copy** | `let b = a` | Shared reference | Shared reference |
| **Shallow Copy** | `{ ...a }` or `Object.assign({}, a)` | New memory location | **Shared reference** |
| **Deep Copy** | `structuredClone(a)` or `JSON.parse(JSON.stringify(a))` | New memory location | **New memory location** |

- # Asynchronous JavaScript & Timers

## Overview

- **Definition:** Asynchronous code executes **without waiting** for previous long-running tasks to finish, meaning it **does not block** the execution of subsequent lines of code (non-blocking execution).
- **Common Examples:** Timers (`setTimeout`, `setInterval`), fetching data from APIs (`fetch`), DOM events, and reading files.

---

## 4 Ways to Perform Asynchronous Operations in JavaScript

1. **`setTimeout()` and `setInterval()`** (Web API Timers)
2. **DOM Events** (`addEventListener`, clicks, inputs, etc.)
3. **Promises** (`.then()`, `.catch()`, `.finally()`)
4. **`async` and `await`**

---

## `setTimeout()` and `setInterval()`

- Both methods belong to the browser's `window` object and accept **2 arguments**:
  1. **Callback Function (Timer Handler):** The function executed after the delay.
  2. **Delay Time (in milliseconds):** `1000 ms = 1 second`.
- **Execution Order:** When multiple `setTimeout()` calls are scheduled, the callback with the **shorter time delay** executes first.

### Key Differences

| Method | Execution Behavior | Stopping Method |
| :--- | :--- | :--- |
| **`setTimeout(callback, delay)`** | Executes the callback **only once** after the specified delay | `clearTimeout(timerId)` |
| **`setInterval(callback, delay)`** | Executes the callback **repeatedly** at every specified delay interval | `clearInterval(timerId)` |

---

## `clearTimeout()` and `clearInterval()`

- Both methods accept **1 argument**—the unique timer ID returned by `setTimeout()` or `setInterval()`—to cancel the scheduled execution.

---

## Code Examples

### 1. Multiple `setTimeout()` Calls (Non-Blocking Order)

```javascript
console.log("Start");
console.log("hello");

setTimeout(() => {
    console.log("Execute after 2 seconds");
}, 2000);

setTimeout(() => {
    console.log("Execute after 1 second");
}, 1000);

setTimeout(() => {
    console.log("Execute after 3 seconds");
}, 3000);

console.log("heyyy");
console.log("End");

// Output Order:
// Start -> hello -> heyyy -> End -> (1s) Execute after 1 second -> (2s) Execute after 2 seconds -> (3s) Execute after 3 seconds
```

---

### 2. `setInterval()` with `clearInterval()` Counter

```javascript
console.log("Good Morning");

let count = 0;
let t2 = setInterval(() => {
    count++;
    console.log("count: ", count);
    if (count === 10) {
        clearInterval(t2); // Stops the interval after 10 executions
    }
}, 2000);

console.log("bye");
```

---

### 3. Canceling a Timer Immediately

```javascript
console.log("Start");

let t1 = setTimeout(() => {
    console.log("This will never run");
}, 4000);

clearTimeout(t1);
console.log("Complete");
```

- # Event Loop (Asynchronous JavaScript)

![[asynchronous code.png|455]]

```mermaid
flowchart TD
    CS["Callstack<br/>(LIFO - Executes Synchronous Code)"]
    ASYNC["Asynchronous Code"]
    WEBAPI["WebAPI (Browser)<br/>(Timer)"]
    CBQ["Callback queue<br/>(setTimeout & setInterval)"]
    MTQ["Microtask queue → Priority<br/>(Promises, async and await)"]
    EL(("Event loop"))

    CS -->|Asynchronous tasks| ASYNC
    ASYNC --> WEBAPI
    WEBAPI -->|"Timehandler / Callback function"| CBQ
    WEBAPI -->|"Promises, async and await"| MTQ
    MTQ -->|1st Priority| EL
    CBQ -->|2nd Priority| EL
    EL -->|Pushes to Callstack when empty| CS
```
*Figure 1: Architecture and execution priority flow of the JavaScript Event Loop, Call Stack, Web APIs, Microtask Queue, and Callback Queue.*

---

## How Asynchronous Execution Works Step-by-Step

1. **Offloading to Web APIs:** When `setTimeout()` or `setInterval()` is called, its callback does **not** execute immediately in the Call Stack. Instead, it is handed over to the browser's **Web API** environment, which starts the timer.
2. **Moving to Queues:** Once the specified timer delay expires, the timer handler (callback function) is moved into the **Callback Queue**. Meanwhile, callbacks from `Promises` and `async`/`await` are placed into the **Microtask Queue**.
3. **Checking the Call Stack:** The **Event Loop** continuously monitors the Call Stack. Once all synchronous code finishes and the Call Stack is completely empty, the Event Loop pushes queued tasks onto the Call Stack for execution—draining the **Microtask Queue** first before moving to the **Callback Queue**.

---

## Core Components

### 1. Callback Queue (Task Queue / Macrotask Queue)
- **Structure:** Follows **FIFO** (First-In, First-Out) order.
- **Purpose:** Stores timer handler callbacks from `setTimeout()` and `setInterval()` (as well as DOM event callbacks) once their Web API operation completes.
- **Priority:** **2nd Priority** (executed only after both the Call Stack and the Microtask Queue are empty).

### 2. Microtask Queue
- **Structure:** Follows **FIFO** (First-In, First-Out) order.
- **Purpose:** Stores high-priority asynchronous callbacks coming from **Promises** (`.then()`, `.catch()`, `.finally()`) and **`async`/`await`**.
- **Priority:** **1st Priority** (higher priority than the Callback Queue—the Event Loop empties the entire Microtask Queue before taking a single task from the Callback Queue).

### 3. Event Loop *(Important)*
- **Definition:** A continuous monitoring mechanism that checks whether the **Call Stack** is empty.
- **Role:** Whenever the Call Stack becomes empty, the Event Loop moves the next pending callback (starting with the Microtask Queue, followed by the Callback Queue) into the Call Stack so JavaScript can execute it.

---

## Microtask Queue vs. Callback Queue Comparison

| Feature | Microtask Queue | Callback Queue |
| :--- | :--- | :--- |
| **Data Structure** | FIFO (First-In, First-Out) | FIFO (First-In, First-Out) |
| **Execution Priority** | **1st Priority (Higher)** | **2nd Priority (Lower)** |
| **Task Sources** | `Promises`, `async`/`await`, `queueMicrotask()` | `setTimeout()`, `setInterval()`, DOM Events |

---

## Execution Order Example

```javascript
console.log("1. Synchronous Start");

setTimeout(() => {
    console.log("4. Callback Queue (setTimeout)");
}, 0);

Promise.resolve().then(() => {
    console.log("3. Microtask Queue (Promise)");
});

console.log("2. Synchronous End");

// Output Order:
// 1. Synchronous Start
// 2. Synchronous End
// 3. Microtask Queue (Promise)   <-- Microtask Queue runs first!
// 4. Callback Queue (setTimeout) <-- Callback Queue runs second!
```

- # DOM (Document Object Model)

## Overview

- **Definition:** DOM stands for **Document Object Model**. It is a tree-like structural representation of an HTML document created by the browser when a webpage loads.
- **Hierarchical Structure:** The HTML document is organized as a node tree with clear **parent-child** and **sibling** relationships.
- **Capabilities:** Using the DOM API in JavaScript, you can dynamically:
  - Access, add/insert, update, and delete HTML elements and their text/HTML content.
  - Set, modify, or remove HTML attributes and CSS styles.
  - Attach event listeners and interactivity to elements (such as `onclick`, form submissions, double-clicking, etc.).

---

## DOM Tree Structure

```mermaid
flowchart TD
    W[window] --> D[document]
    D --> H[html]
    
    H --> HEAD[head]
    H --> BODY[body]
    
    HEAD --> M0["meta<br>[0]"]
    HEAD --> M1["meta<br>[1]"]
    HEAD --> T2["title<br>[2]"]
    
    C1([children]) --> M0
    C1 --> M1
    C1 --> T2
    
    BODY --> D0["div<br>[0]"]
    BODY --> N1["nav<br>[1]"]
    BODY --> S2["script<br>[2]"]
    
    C2([children]) --> D0
    C2 --> N1
    C2 --> S2
```
*Figure 1: Hierarchical DOM tree showing `window` $\rightarrow$ `document` $\rightarrow$ `html` branching into `head` and `body` child elements.*

---

## The `document` Object

- **Definition:** `document` is a core object residing inside the browser's `window` object (`window.document`) that represents the entire loaded DOM tree.
- **Role:** It serves as the entry point to the webpage's content and provides built-in selector and manipulation methods to target and modify HTML elements.

---

## DOM Selector Methods

### 1. `document.getElementById("id")`
- Targets a **single** HTML element matching the given `id` string.
- **Return Value:** Returns the matching `HTMLElement` object, or `null` if no element with that ID exists.

### 2. `document.getElementsByClassName("className")`
- Targets **one or multiple** HTML elements that share the specified CSS class name.
- **Return Value:** Returns a live `HTMLCollection` containing all matching elements, or an empty `HTMLCollection` (`[]`) if none are found.

### 3. `document.getElementsByTagName("tagName")`
- Targets all HTML elements matching the given HTML tag name (e.g., `"div"`, `"p"`, `"li"`).
- **Return Value:** Returns a live `HTMLCollection` of matching elements, or an empty `HTMLCollection` if none exist.

### 4. `document.querySelector("cssSelector")`
- Targets an HTML element using any valid **CSS selector** (`#id`, `.class`, `tagName`, or complex combinations).
- **Return Value:** Returns only the **first matching element**, or `null` if no match is found.

### 5. `document.querySelectorAll("cssSelector")`
- Targets **all** HTML elements matching the given CSS selector (`#id`, `.class`, `tagName`, etc.).
- **Return Value:** Returns a static `NodeList` containing every matching element, or an empty `NodeList` if none are found.

---

## DOM Selector Methods Comparison

| Method | Selector Argument | Matches Returned | Return Type (Found) | Return Value (Not Found) |
| :--- | :--- | :--- | :--- | :--- |
| **`getElementById()`** | ID string (`"header"`) | Single (First) | `HTMLElement` | `null` |
| **`getElementsByClassName()`** | Class string (`"card"`) | All matches | `HTMLCollection` (Live) | Empty `HTMLCollection` |
| **`getElementsByTagName()`** | Tag string (`"p"`) | All matches | `HTMLCollection` (Live) | Empty `HTMLCollection` |
| **`querySelector()`** | CSS selector (`"#id"`, `".cls"`, `"tag"`) | Single (First) | `HTMLElement` | `null` |
| **`querySelectorAll()`** | CSS selector (`"#id"`, `".cls"`, `"tag"`) | All matches | `NodeList` (Static) | Empty `NodeList` |

---

## Code Examples

```javascript
// 1. Target by ID (returns single element or null)
const title = document.getElementById("main-title");

// 2. Target by Class Name (returns HTMLCollection)
const cards = document.getElementsByClassName("card");

// 3. Target by Tag Name (returns HTMLCollection)
const paragraphs = document.getElementsByTagName("p");

// 4. Target first match with CSS selector
const firstCard = document.querySelector(".card");
const navBar = document.querySelector("#navbar");

// 5. Target all matches with CSS selector (returns NodeList)
const allCards = document.querySelectorAll(".card");
allCards.forEach((card) => {
    console.log(card.textContent);
});
```

- # DOM Collections & Element Manipulation

## 1. Difference Between `HTMLCollection` and `NodeList`

- **Array-Like Objects:** Both `HTMLCollection` and `NodeList` are indexed, array-like objects (not true JavaScript `Array` instances), meaning you can access items by index (`collection[0]`) and check their size using `.length`.
- **Iteration Difference (`forEach`):** `NodeList` natively supports the `.forEach()` method, whereas `HTMLCollection` does **not** support `.forEach()` directly.
- **Converting to a Real Array:** Both collections can be converted into a true JavaScript array using `Array.from()` (or the spread operator `[...collection]`) so you can use array methods like `.map()`, `.filter()`, and `.forEach()`.

| Feature | `HTMLCollection` | `NodeList` |
| :--- | :--- | :--- |
| **Returned By** | `getElementsByClassName()`, `getElementsByTagName()` | `querySelectorAll()`, `childNodes` |
| **Indexing & `.length`** | Yes (`collection[0]`, `.length`) | Yes (`list[0]`, `.length`) |
| **Supports `.forEach()`** | **No** (must convert to Array first) | **Yes** (natively supported) |
| **Live vs. Static** | Usually **Live** (auto-updates when DOM changes) | Usually **Static** (`querySelectorAll` snapshot) |

---

## 2. `Array.from()`

- **Purpose:** Converts array-like or iterable objects (such as an `HTMLCollection`, `NodeList`, `arguments`, or a `String`) into a standard JavaScript `Array`.
- **Return Value:** Returns a new `Array` containing all elements.

```javascript
const items = document.getElementsByClassName("item"); // HTMLCollection
const itemsArray = Array.from(items);                  // True Array

itemsArray.forEach((el) => console.log(el.innerText));
```

---

## 3. Creating & Modifying Elements

### `document.createElement(tagName)`
- Creates a new HTML element node in memory based on the `tagName` string passed as an argument (e.g., `"div"`, `"p"`, `"li"`).

```javascript
const newDiv = document.createElement("div");
```

### `innerText` vs. `innerHTML`
- **`innerText`:** Sets or gets the **plain text content** of an element (any HTML tags passed as a string are rendered literally as text).
- **`innerHTML`:** Sets or gets the **HTML markup and child elements** inside an element (parses HTML tags into actual DOM nodes).

```javascript
element.innerText = "Hello World";
element.innerHTML = "<strong>Hello</strong> <span>World</span>";
```

### `id` and `className` Properties
- **`id`:** Sets or updates the `id` attribute of an HTML element.
- **`className`:** Sets or replaces the `class` attribute string of an HTML element *(written in camelCase in JavaScript)*.

```javascript
element.id = "hero-banner";
element.className = "card active-card";
```

### `style` Property
- Applies inline CSS styles directly to an HTML element using camelCase CSS property names (e.g., `backgroundColor`, `fontSize`).

```javascript
element.style.color = "white";
element.style.backgroundColor = "teal";
```

---

## 4. Inserting Elements into the DOM (`append`, `appendChild`, `prepend`)

### `append()`
- Inserts **one or multiple** nodes or plain text strings at the **end** (inside, after the last child) of a parent element.

```javascript
parentElement.append(childNode, "Extra text");
```

### `appendChild()`
- Inserts a **single** DOM element node at the **end** (inside, after the last child) of a parent element. Does not accept plain strings or multiple arguments.

```javascript
parentElement.appendChild(childElement);
```

### `prepend()`
- Inserts **one or multiple** nodes or plain text strings at the **beginning** (inside, before the first child) of a parent element.

```javascript
parentElement.prepend(childNode);
```

### Insertion Methods Comparison

| Method | Position Inside Parent | Accepts Multiple Arguments? | Accepts Plain Text Strings? |
| :--- | :--- | :---: | :---: |
| **`prepend()`** | **Start** (before first child) | Yes | Yes |
| **`append()`** | **End** (after last child) | Yes | Yes |
| **`appendChild()`** | **End** (after last child) | No (1 Node only) | No (Node only) |

- # DOM Attribute Methods & `classList`

## 1. HTML Attribute Methods

### 1. `setAttribute(attributeName, attributeValue)`
- Sets a new attribute or updates an existing attribute's value on an HTML element.
- Accepts **2 string arguments**: `(attributeName, attributeValue)`.
- If a boolean attribute has no value (e.g., `disabled`), pass an **empty string (`""`)** as the second argument; omitting the second argument throws an error.

### 2. `getAttribute(attributeName)`
- Retrieves the value of the specified attribute as a string.
- Returns `null` if the attribute does not exist on the element.

### 3. `removeAttribute(attributeName)`
- Completely removes the specified attribute (both name and value) from the HTML element. Accepts **1 string argument**.

### 4. `hasAttribute(attributeName)`
- Checks whether the specified attribute exists on the element, returning a **Boolean** (`true` if present, `false` otherwise).

### Attribute Methods Summary

| Method | Arguments | Return Value | Purpose |
| :--- | :--- | :--- | :--- |
| **`setAttribute()`** | `(name, value)` | `undefined` | Adds or updates an attribute |
| **`getAttribute()`** | `(name)` | `string` or `null` | Reads an attribute's value |
| **`removeAttribute()`** | `(name)` | `undefined` | Deletes an attribute |
| **`hasAttribute()`** | `(name)` | `boolean` (`true`/`false`) | Checks if an attribute exists |

---

## 2. `classList` Property & Methods

- **Definition:** `element.classList` returns a live `DOMTokenList` containing all CSS classes assigned to the element.
- **Advantage over `className`:** Allows you to cleanly add, remove, check, or toggle individual classes without overwriting the entire `class` string.
- **Built-in Properties:** Includes `.length` (number of classes) and `.value` (full class string).

### Core `classList` Methods

1. **`add(class1, class2, ...)`**
   - Inserts **one or multiple** CSS class names onto the element (ignores duplicates if already present).
2. **`remove(class1, class2, ...)`**
   - Removes **one or multiple** specified CSS class names from the element.
3. **`contains(className)`**
   - Checks if the specified class exists on the element and returns `true` or `false`.
4. **`toggle(className)`**
   - Acts as an on/off switch: if `className` is present, it **removes** it; if `className` is absent, it **adds** it.

---

## 3. Complete HTML & JavaScript Example

### HTML (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <p class="demo1 demo2 demo3 demo4">
        This is a paragraph.
    </p>
    <script src="app.js"></script>
</body>
</html>
```

### JavaScript (`app.js`)

```javascript
// 1. Attribute Methods
let image = document.createElement("img");
image.setAttribute("src", "");
image.setAttribute("alt", "This image path is incorrect");

console.log(image.getAttribute("alt")); // "This image path is incorrect"
console.log(image.getAttribute("src")); // ""
console.log(image.getAttribute("id"));  // null

image.removeAttribute("alt");
console.log(image.hasAttribute("src")); // true
console.log(image.hasAttribute("alt")); // false

// Creating and prepending an anchor tag
let anchor = document.createElement("a");
anchor.setAttribute("href", "https://www.amazon.com");
anchor.setAttribute("target", "_blank");
anchor.innerText = "Go to Amazon";
document.body.prepend(anchor);

// 2. classList Manipulation
let para = document.querySelector("p");

para.classList.add("demo5", "demo6");
console.log(para.classList);        // DOMTokenList(6) ["demo1", "demo2", "demo3", "demo4", "demo5", "demo6"]
console.log(para.classList[0]);     // "demo1"
console.log(para.classList[2]);     // "demo3"
console.log(para.classList.length); // 6
console.log(para.classList.value);  // "demo1 demo2 demo3 demo4 demo5 demo6"

para.classList.remove("demo4", "demo2");

console.log(para.classList.contains("demo5")); // true
console.log(para.classList.contains("demo6")); // true

para.classList.toggle("demo45"); // Adds "demo45" (was not present)
para.classList.toggle("demo5");  // Removes "demo5" (was present)
```

- # DOM Events

- **Definition:** Events are actions or occurrences that happen on HTML elements in the browser (triggered either by the user or by the browser itself).
- **Common Examples:** `click`, mouse events (`mouseover`, `mouseout`), keyboard events (`keydown`, `keyup`), `submit`, `input`, and `change`.

---

## How to Handle Events

There are two main ways to handle events in JavaScript (plus inline HTML attributes like `<button onclick="...">`, which are generally avoided in modern code):
1. **Event Handler Property**
2. **Using `addEventListener()`** *(Recommended)*

| Feature | Event Handler Property (`element.onclick`) | `addEventListener()` |
| :--- | :--- | :--- |
| **Multiple Handlers** | Overwrites any previous handler for that event | Allows multiple handlers on the same event |
| **Propagation Control** | Only runs during the bubbling phase | Supports both capturing (`true`) and bubbling (`false`) |
| **Options Support** | None | Supports `{ once: true, passive: true, capture: true }` |

---

## The Event Object (`e` or `event`)

When an event occurs, the browser creates an **Event Object** containing details about the event (such as `e.target`, `e.type`, `e.key`, or mouse coordinates) and passes it automatically as the first argument to the handler function.

| Event Name | Event Object Type |
| :--- | :--- |
| `click` | `PointerEvent` (or `MouseEvent`) |
| `keyup` | `KeyboardEvent` |
| `keydown` | `KeyboardEvent` |
| `keypress` | `KeyboardEvent` *(Deprecated)* |
| `mouseover` | `MouseEvent` |
| `mouseout` | `MouseEvent` |
| `submit` | `SubmitEvent` |

---

## Methods of Handling Events (Detailed)

### 1. Event Handler Property
- Prefixed with `"on"` (e.g., `onclick`, `onsubmit`, `onmouseover`).
- Accepts a single function reference as its value.
- Inside a regular function handler, the `this` keyword refers to the **target element** (whereas inside an **arrow function**, `this` inherits from the outer lexical scope).

```javascript
const btn = document.querySelector("button");

btn.onclick = function () {
  console.log(this); // <button>Add to cart</button>
};
```

### 2. Using `addEventListener()`
- Attaches an event listener without overwriting existing ones. It takes **three arguments**:

```javascript
element.addEventListener(eventType, eventHandler, options);
```

1. **`eventType`:** A `String` specifying the event name without `"on"` (e.g., `"click"`, `"keydown"`, `"submit"`).
2. **`eventHandler`:** The callback function executed when the event fires.
3. **`options` *(optional)*:** A boolean or configuration object:
   - `true` / `{ capture: true }`: Runs during the **capturing** phase.
   - `false` / `{ capture: false }` *(default)*: Runs during the **bubbling** phase.
   - `{ once: true }`: Automatically removes the listener after it runs once.

---

## Types of Events in DOM

### a) Click Event
- **`click`:** Fires when the user clicks (presses and releases) a pointing device on an element.

### b) Mouse Events
1. **`mouseover`:** Fires when the cursor moves onto an element (or any of its child elements).
2. **`mouseout`:** Fires when the cursor leaves an element (or moves onto a child element).
> **Interview Tip:** `mouseenter` and `mouseleave` are similar, except they do **not** bubble when moving over child elements.

### c) Keyboard Events
1. **`keydown`:** Fires when a key is first pressed down; triggers for **all keys** (including Shift, Ctrl, Arrow keys, Escape).
2. **`keyup`:** Fires when a key is released; triggers for **all keys**.
3. **`keypress`:** Fires only for keys that produce a character value. *(Note: Deprecated in modern browsers—use `keydown` instead).*

### d) Form & Input Events
1. **`submit`:** Fires on the `<form>` element when submitted. By default, submitting reloads the page—call `e.preventDefault()` to stop it.
2. **`input`:** Fires **immediately and continuously** every time the value of an `<input>`, `<textarea>`, or `<select>` changes.
3. **`change`:** Fires only after the value has changed **and** the element loses focus (`blur`).

---

## Controlling Event Behavior & Propagation

### `e.preventDefault()`
- Stops the browser's default action for an element (e.g., preventing a `<form>` from refreshing the page, or preventing an `<a>` tag from navigating to its `href`).

### Event Bubbling, Capturing & `e.stopPropagation()`
1. **Capturing Phase (Top $\rightarrow$ Down):** The event travels down from `window` $\rightarrow$ `document` $\rightarrow$ `<html>` $\rightarrow$ `<body>` $\rightarrow$ target element.
2. **Target Phase:** The event reaches the actual element that was interacted with (`e.target`).
3. **Bubbling Phase (Bottom $\rightarrow$ Up):** The event bubbles back up from the target element to `window` *(default behavior)*.
- **`e.stopPropagation()`:** Stops the event from traveling further up (bubbling) or down (capturing) the DOM tree.

### Event Delegation
- Instead of attaching separate listeners to many child elements, attach **one** listener to a common parent and check `e.target` (or `e.target.closest()`). This saves memory and automatically works for dynamically added elements.

---

## How to Fetch Data from a Form

- **Using the `.value` property:** Retrieves the current text inside an `<input>`, `<textarea>`, or `<select>` element.
```javascript
const inputField = document.querySelector("#username");
console.log(inputField.value);
```

---

## Practice Sandbox (HTML + CSS + JS)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>DOM Events Practice</title>
    <style>
      h1 {
        color: blue;
        text-align: right;
        text-transform: uppercase;
        text-decoration: line-through;
      }
      p {
        font-size: 20px;
        word-spacing: 5px;
        font-weight: bold;
      }
      a {
        text-decoration: none;
      }
      div {
        height: 100px;
        width: 100px;
        border: 2px solid blue;
        transition: 0.2s;
      }
      div:hover {
        background-color: yellow;
        border-radius: 50%;
      }
      button {
        border: none;
        background-color: red;
        padding: 10px 16px;
        border-radius: 5px;
        color: white;
        font-weight: bold;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <a href="https://www.google.com">google</a>
    <h1>heading1</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
    <div></div>
    <br /><br />
    <button>Add to cart</button>

    <hr />

    <!-- Form added to practice submit, input, change, and .value -->
    <form id="userForm">
      <input type="text" id="nameInput" placeholder="Type your name..." />
      <button type="submit">Submit</button>
    </form>

    <script>
      const link = document.querySelector("a");
      const box = document.querySelector("div");
      const cartBtn = document.querySelector("button");
      const form = document.querySelector("#userForm");
      const nameInput = document.querySelector("#nameInput");

      // 1. Prevent default link navigation
      link.addEventListener("click", (e) => {
        e.preventDefault();
        console.log("Blocked navigation to:", link.href);
      });

      // 2. Mouse events on <div>
      box.addEventListener("mouseover", () => console.log("Mouse entered box"));
      box.addEventListener("mouseout", () => console.log("Mouse left box"));

      // 3. Click event on <button>
      cartBtn.addEventListener("click", function () {
        this.innerText = "Added to cart ✓";
        this.style.backgroundColor = "green";
      });

      // 4. Input vs Change events
      nameInput.addEventListener("input", (e) => {
        console.log("Live typing (input):", e.target.value);
      });

      nameInput.addEventListener("change", (e) => {
        console.log("Committed value on blur (change):", e.target.value);
      });

      // 5. Form submit event
      form.addEventListener("submit", (e) => {
        e.preventDefault(); // Prevents page reload
        console.log("Form submitted with value:", nameInput.value);
      });
    </script>
  </body>
</html>
```

- # Event Propagation & Event Delegation

## 1. Event Propagation

- **Definition:** Event propagation is the process that defines how an event travels (propagates) through the DOM tree to reach its target element and what happens afterward.
- When an event occurs on a child element, it does not just affect that element—it also passes through its ancestor (parent) elements depending on the propagation phase.
- The event starts from the root (`window` \(\rightarrow\) `document`), travels down the DOM tree to the target element, and then bubbles back up to the root.

---

### Three Phases of Event Propagation

1. **Capturing Phase (Trickling):** The event travels **down** from `window` \(\rightarrow\) `document` to the target element.
2. **Target Phase:** The event reaches the actual element that triggered the event (`event.target`).
3. **Bubbling Phase:** The event travels **back up** from the target element to `document` \(\rightarrow\) `window` *(default behavior)*.

```text
window / document (root) ───────────────────────► window / document
   │                                                  ▲
   ▼ (1. Capturing Phase)                             │ (3. Bubbling Phase)
┌───────────────────────────────────────────────────────┐
│ grandparent                                           │
│  ┌─────────────────────────────────────────────────┐  │
│  │ parent                                          │  │
│  │  ┌───────────────────────────────────────────┐  │  │
│  │  │ child  ───────────────────► [2. Target]   │  │  │
│  │  └───────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────┘
```

> [!NOTE] Enabling Capturing Phase
> By default, event listeners run during the **bubbling phase** (`capture: false`). To run a listener during the **capturing phase**, pass `{ capture: true }` (or `true`) as the third argument in `addEventListener()`:
> ```javascript
> element.addEventListener("click", handler, { capture: true });
> ```

#### Example: Capturing vs. Bubbling Execution Order
```javascript
const grandparent = document.querySelector("#grandparent");
const parent = document.querySelector("#parent");
const child = document.querySelector("#child");

// Runs 1st (Capturing: Top -> Down)
grandparent.addEventListener("click", () => {
  console.log("Grandparent - Capturing");
}, { capture: true });

// Runs 2nd (Target)
child.addEventListener("click", () => {
  console.log("Child - Target");
});

// Runs 3rd (Bubbling: Bottom -> Up)
parent.addEventListener("click", () => {
  console.log("Parent - Bubbling");
});

// Runs 4th (Bubbling: Bottom -> Up)
grandparent.addEventListener("click", () => {
  console.log("Grandparent - Bubbling");
});
```

---

### `event.eventPhase` Property

- Returns a number indicating which phase of propagation is currently executing:
  - `1` $\rightarrow$ **Capturing Phase**
  - `2` $\rightarrow$ **Target Phase**
  - `3` $\rightarrow$ **Bubbling Phase**

```javascript
element.addEventListener("click", (e) => {
  console.log("Current Phase:", e.eventPhase); // 1, 2, or 3
});
```

---

### `e.stopPropagation()` vs. `e.stopImmediatePropagation()`

Both methods stop the event from traveling further up or down the DOM tree, but they differ when **multiple listeners** are attached to the same element:

| Method | Stops Parent/Child Listeners? | Stops Other Listeners on the **Same** Element? |
| :--- | :--- | :--- |
| **`e.stopPropagation()`** | Yes | **No** (other listeners on the same element still run) |
| **`e.stopImmediatePropagation()`** | Yes | **Yes** (blocks all remaining listeners on the same element) |

#### Example:
```javascript
const btn = document.querySelector("button");

btn.addEventListener("click", (e) => {
  console.log("First listener on button");
  e.stopPropagation();            // Second listener STILL runs; parent listeners do NOT
  // e.stopImmediatePropagation(); // Second listener is ALSO blocked
});

btn.addEventListener("click", () => {
  console.log("Second listener on button");
});
```

---

### `removeEventListener()`

- Removes an event listener that was previously attached with `addEventListener()`.
- **Syntax:**
  ```javascript
  element.removeEventListener(eventType, eventHandler, options);
  ```
- **Rules to Remember:**
  1. You **must pass the exact same function reference** used when adding the listener (inline arrow/anonymous functions cannot be removed).
  2. If `{ capture: true }` (or `true`) was passed in `addEventListener()`, you must pass the same capture flag in `removeEventListener()`.

#### Example:
```javascript
function handleClick() {
  console.log("Button clicked!");
}

// Add listener
btn.addEventListener("click", handleClick, { capture: true });

// Remove listener (matches eventType, function reference, and capture option)
btn.removeEventListener("click", handleClick, { capture: true });
```

> [!NOTE] Executing an Event Only Once
> To make an event handler run once and automatically remove itself afterward, pass `{ once: true }` as the third argument:
> ```javascript
> element.addEventListener("click", handleClick, { once: true });
> ```

---

## 2. Event Delegation

- **Definition:** Event delegation is a pattern where you attach **a single event listener to a common parent element** instead of attaching separate listeners to multiple child elements.
- It works because events **bubble up** from the clicked child element to the parent element.
- Inside the parent's handler, **`event.target`** identifies the exact child element that triggered the event.

### Why Use Event Delegation?
1. **Better Performance & Less Memory:** One listener on a parent `<ul>` instead of 100 listeners on 100 `<li>` items.
2. **Handles Dynamic Elements:** Newly added child elements automatically work without needing to attach new event listeners.

### `event.target` vs. `event.currentTarget`
- **`event.target`:** The exact child element that originally triggered the event (e.g., the clicked `<li>` or nested `<span>`).
- **`event.currentTarget`:** The element to which the event listener is attached (e.g., the parent `<ul>`).

#### Example:
```html
<ul id="taskList">
  <li>Learn Event Capturing</li>
  <li>Learn Event Bubbling</li>
  <li>Learn Event Delegation</li>
</ul>

<script>
  const taskList = document.querySelector("#taskList");

  taskList.addEventListener("click", (e) => {
    // Use .closest("li") in case the <li> contains nested tags like <span> or <b>
    const clickedItem = e.target.closest("li");

    if (clickedItem && taskList.contains(clickedItem)) {
      console.log("Target (clicked):", e.target);
      console.log("CurrentTarget (listener):", e.currentTarget);
      clickedItem.style.textDecoration = "line-through";
    }
  });
</script>
```

> [!TIP] Interview Note: Non-Bubbling Events
> Not all events bubble. Events like **`focus`**, **`blur`**, **`mouseenter`**, **`mouseleave`**, **`load`**, and element-level **`scroll`** do not bubble. To use event delegation with focus events, use **`focusin`** and **`focusout`** instead.

- # Generator Functions

- **Definition:** A **Generator Function** is a special type of function that can **pause its execution** and resume later from the exact point where it left off.
- It is declared using an **asterisk (`*`)** after the `function` keyword (`function* name()` or `function *name()`).
- Unlike regular functions that return only one value and exit, generators can yield **multiple values** over time using the **`yield`** keyword.
- You can also include a **`return`** statement—it immediately terminates the generator and sets `done: true` (any `yield` statements after `return` are unreachable).

---

## Syntax

```javascript
function* function_name() {
  yield value1;
  yield value2;
  return finalValue; // Optional: terminates the generator
}
```

---

## Generator Object & States

- Calling a generator function does **not** run its body immediately. Instead, it returns a **Generator Object** (which implements both the **Iterable** and **Iterator** protocols).
- A Generator Object has two internal states:
  1. **`suspended`:** Function execution is paused at a `yield` (not yet completed).
  2. **`closed`:** Function execution has finished (reached the end of the function, hit a `return` statement, or threw an uncaught error).

---

## Controlling Execution with `.next()`

- Calling **`.next()`** on the generator object executes the code from the current position up to the next `yield` (or `return`).
- If there are **$n$ `yield` statements**, you must call `.next()` **$n + 1$ times** to complete execution and move the state to `closed`.
- Each `.next()` call returns an object with two properties:
  - **`value`:** The yielded (or returned) value (`undefined` if no value is returned at the end).
  - **`done`:** A boolean (`false` while `suspended`, `true` once `closed`).

### Basic Example
```javascript
function* numberGenerator() {
  console.log("Start");
  yield 10;
  console.log("Middle");
  yield 20;
  console.log("End");
  return 30;
}

const gen = numberGenerator(); // Does NOT log "Start" yet; state is "suspended"

console.log(gen.next()); // Logs "Start"  -> { value: 10, done: false }
console.log(gen.next()); // Logs "Middle" -> { value: 20, done: false }
console.log(gen.next()); // Logs "End"    -> { value: 30, done: true }  (state is now "closed")
console.log(gen.next()); //                -> { value: undefined, done: true }
```

---

## Additional Generator Capabilities (Interview Essentials)

### 1. Passing Values Back into `.next(arg)`
- You can send data **into** a paused generator by passing an argument to `.next(value)`.
- The passed argument replaces the `yield` expression where the generator was paused. *(Note: Any argument passed to the very first `.next()` is ignored because execution hasn't paused at a `yield` yet).*

```javascript
function* greetUser() {
  const name = yield "What is your name?";
  yield `Hello, ${name}!`;
}

const greeter = greetUser();
console.log(greeter.next());         // { value: "What is your name?", done: false }
console.log(greeter.next("Aarav"));  // { value: "Hello, Aarav!", done: false }
console.log(greeter.next());         // { value: undefined, done: true }
```

### 2. Iterating with `for...of` & Spread Operator (`...`)
- Because a Generator Object is an **iterable**, you can loop over it directly with `for...of` or unpack it with `[...gen]`.
- **Important:** `for...of` and `...` stop as soon as `done: true`, meaning they **ignore** the final `return` value.

```javascript
function* colors() {
  yield "Red";
  yield "Green";
  yield "Blue";
  return "Yellow"; // Ignored by for...of and spread
}

for (const color of colors()) {
  console.log(color); // "Red", "Green", "Blue"
}

console.log([...colors()]); // ["Red", "Green", "Blue"]
```

### 3. Delegating to Another Generator (`yield*`)
- Use **`yield*`** to delegate execution to another generator or any iterable (like an array or string).

```javascript
function* subGen() {
  yield 2;
  yield 3;
}

function* mainGen() {
  yield 1;
  yield* subGen(); // Delegates to subGen
  yield 4;
}

console.log([...mainGen()]); // [1, 2, 3, 4]
```

> [!TIP] Common Real-World & Interview Use Cases
> - **Infinite Sequences / Lazy Evaluation:** Generating IDs or Fibonacci numbers on demand without freezing memory (`while (true) { yield id++; }`).
> - **Custom Iterators:** Easily making plain objects iterable using `[Symbol.iterator] = function* () { ... }`.
> - **Arrow Functions:** Generator functions **cannot** be written as arrow functions (`const gen = *() => {}` is a `SyntaxError`).

- # Promises

- **Definition:** A **Promise** is an object representing the eventual completion (or failure) of an **asynchronous operation** in JavaScript and its resulting value.
- Promises solve the problem of **Callback Hell** (deeply nested callbacks) and provide cleaner, chainable error handling.

---

## Four Stages (States) of a Promise

1. **Pending:**
   - The initial state of a Promise.
   - Indicates the asynchronous task is still in progress (neither fulfilled nor rejected).
2. **Fulfilled (Resolved):**
   - The asynchronous task completed successfully.
   - Carries a **resolved value / result**.
3. **Rejected:**
   - The asynchronous task failed or encountered an error.
   - Carries a **rejection reason / error**.
4. **Settled:**
   - A general term meaning the Promise is no longer pending—it has reached a final state (either **Fulfilled** or **Rejected**).

> [!IMPORTANT] Immutability of a Settled Promise
> Once a Promise is **settled** (fulfilled or rejected), its state and result are **permanent** and cannot change again. Any subsequent calls to `resolve()` or `reject()` inside the executor function are ignored.

---

## Creating a Promise Object

- To create a new Promise, invoke the **`new Promise()`** constructor.
- It accepts one callback function called the **Executor Function**, which executes **synchronously (immediately)** when the Promise is created.
- The executor function receives **two parameters** (provided by the JavaScript engine):
  1. **`resolve(value)`:** Transitions the Promise from `pending` $\rightarrow$ `fulfilled` with `value`.
  2. **`reject(error)`:** Transitions the Promise from `pending` $\rightarrow$ `rejected` with `error`.

### Syntax
```javascript
const promise = new Promise((resolve, reject) => {
  // Asynchronous operation
});
```

### Example: Creating a Promise
```javascript
const p1 = new Promise((res, rej) => { // Executor Function
  const success = true;

  setTimeout(() => {
    if (success) {
      res("Data fetched successfully!");
    } else {
      rej(new Error("Failed to fetch data."));
    }
  }, 1000);
});
```

---

## Handling Promise Results & Errors (Instance Methods)

We consume Promise outcomes using **Promise Instance Methods**:

1. **`.then(onFulfilled, onRejected)`:** Executes when the Promise is **Fulfilled** (and optionally handles rejection via a second callback).
2. **`.catch(onRejected)`:** Executes when the Promise is **Rejected** (shorthand for `.then(null, onRejected)`).
3. **`.finally(onFinally)`:** Executes when the Promise is **Settled** (whether fulfilled or rejected). It takes **no arguments** and is used for cleanup tasks (like hiding a loading spinner).

- **None** of the three callbacks run while the Promise is still **Pending**.
- Every `.then()`, `.catch()`, and `.finally()` returns a **new Promise**, enabling **Promise Chaining**.

### Example: `.then()`, `.catch()`, and `.finally()`
```javascript
p1.then((result) => {
  console.log("Success:", result);
})
  .catch((error) => {
    console.error("Error:", error.message);
  })
  .finally(() => {
    console.log("Operation settled (cleanup done).");
  });
```

> [!NOTE] Handling Errors Using Only `.then()`
> You can handle both fulfilled and rejected states inside a single `.then()` by passing **two callback functions**:
> - **First callback:** Runs if the Promise is **Fulfilled**.
> - **Second callback:** Runs if the Promise is **Rejected**.
> ```javascript
> promise.then(
>   (result) => { /* Fulfilled logic */ },
>   (error) => { /* Rejected logic */ }
> );
> ```
> **Interview Tip:** `.then(successFn).catch(errorFn)` is preferred over `.then(successFn, errorFn)` because `.catch()` also catches errors thrown inside `successFn` itself.

---

## Promise Chaining

- Returning a value inside `.then()` automatically wraps it in a resolved Promise and passes it to the next `.then()` in the chain.
- Throwing an error (or returning a rejected Promise) skips remaining `.then()` blocks and jumps straight to the nearest `.catch()`.

```javascript
Promise.resolve(5)
  .then((num) => num * 2)      // 10
  .then((num) => num + 3)      // 13
  .then((final) => {
    console.log("Final Result:", final); // 13
  })
  .catch((err) => console.error(err));
```

---

## Promise Static Methods (Interview Essentials)

| Method | Behavior | Resolves When... | Rejects When... |
| :--- | :--- | :--- | :--- |
| **`Promise.all(iterable)`** | Waits for all Promises to succeed (*fail-fast*) | **All** Promises fulfill (returns array of results) | **Any single** Promise rejects (returns that error immediately) |
| **`Promise.allSettled(iterable)`** | Waits for all Promises to finish regardless of outcome | **All** Promises settle (returns array of `{ status, value/reason }`) | Never rejects |
| **`Promise.race(iterable)`** | Returns the outcome of the fastest Promise | The **first** Promise to settle fulfills | The **first** Promise to settle rejects |
| **`Promise.any(iterable)`** | Waits for the first successful Promise | The **first** Promise fulfills | **All** Promises reject (throws `AggregateError`) |

> [!TIP] Event Loop & Microtask Queue
> Promise callbacks (`.then`, `.catch`, `.finally`) do **not** go to the regular Callback/Macrotask Queue (where `setTimeout` lives). They are placed in the **Microtask Queue**, which has **higher priority** and always empties completely before the next macrotask executes.

- # `fetch()` API & `response.json()`

## `window.fetch()` / `fetch()`

- **Definition:** `fetch()` is a built-in browser API used to make network requests and retrieve or modify data from an API endpoint or local JSON file.
- **Syntax:**
  ```javascript
  fetch(url, options); // options is optional (defaults to a GET request)
  ```
- Using the optional `options` object, `fetch()` can **read (`GET`), create (`POST`), update (`PUT`/`PATCH`), and delete (`DELETE`)** data on a server.
- `fetch()` always returns a **Promise**:
  - **Fulfilled (Resolved):** When the server responds (even if the HTTP status is `404` or `500`).
  - **Rejected:** Only when a **network-level failure** occurs (e.g., no internet connection, DNS failure, blocked by CORS).
- When fulfilled, the Promise resolves to a **`Response` object**, which contains metadata about the HTTP response (such as `status`, `ok`, `statusText`, `headers`, and `url`) along with a readable body stream.

---

## `response.json()` / `.json()`

- **Definition:** `response.json()` reads the raw JSON response stream to completion and parses it into a **native JavaScript object/array** (similar to `JSON.parse()`).
- Because reading a network stream takes time, `response.json()` is asynchronous and **also returns a Promise**.
- When this second Promise fulfills, it resolves to the **actual parsed JavaScript data**, not the `Response` metadata object.
- *(Note: A `Response` body stream can only be consumed **once**—calling `response.json()` twice on the same response throws a `TypeError`.)*

---

## Code Examples

### 1. Basic `GET` Request with `.then()` Chaining
```javascript
fetch("https://typicode.com")
  .then((response) => {
    // Check response.ok (true for HTTP status 200-299)
    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }
    return response.json(); // Returns a Promise containing parsed JS data
  })
  .then((data) => {
    console.log("Parsed User Data:", data);
  })
  .catch((error) => {
    console.error("Fetch failed:", error.message);
  });
```

### 2. Using `async` / `await` (Modern Approach)
```javascript
async function getUser() {
  try {
    const response = await fetch("https://typicode.com");

    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }

    const data = await response.json();
    console.log("User:", data);
  } catch (error) {
    console.error("Error:", error.message);
  }
}

getUser();
```

### 3. Sending Data with `POST` (`options` Object)
- When sending JSON data (`POST`, `PUT`, `PATCH`), include `method`, `headers`, and a stringified `body` (`JSON.stringify()`).

```javascript
async function createPost() {
  const response = await fetch("https://typicode.com", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      title: "JavaScript Notes",
      body: "Learning the Fetch API",
      userId: 1,
    }),
  });

  const createdData = await response.json();
  console.log("Created:", createdData);
}
```

---

## Key `Response` Properties & Methods (Interview Essentials)

| Property / Method | Description |
| :--- | :--- |
| **`response.status`** | Numeric HTTP status code (e.g., `200`, `201`, `404`, `500`) |
| **`response.ok`** | Boolean: `true` if `status` is in the range `200–299`, otherwise `false` |
| **`response.statusText`** | Status message string (e.g., `"OK"`, `"Not Found"`) |
| **`response.json()`** | Parses body stream as JSON $\rightarrow$ returns Promise with JS object |
| **`response.text()`** | Reads body stream as plain text $\rightarrow$ returns Promise with string |
| **`response.blob()`** | Reads body stream as binary data (e.g., images/files) $\rightarrow$ returns Promise with `Blob` |

> [!IMPORTANT] Classic Interview Question: Does `fetch()` reject on a `404` or `500` error?
> **No.** `fetch()` only rejects on **network failures** (like being offline). If the server returns a `404 Not Found` or `500 Internal Server Error`, `fetch()` still **resolves** with a `Response` object where `response.ok` is `false`. You must manually check `if (!response.ok)` and `throw new Error(...)` to trigger `.catch()`.

- # `async` / `await`

- **`async` / `await`** is syntactic sugar built on top of **Promises** that allows you to write asynchronous code in a clean, synchronous-looking style without `.then()` chaining.

---

## `async` Function

- An **`async` function** is declared using the `async` keyword before a function definition.
- An `async` function **always returns a Promise**, even if you return a plain value:
  1. **Fulfilled (Resolved):** If the function returns a non-Promise value (e.g., `return 42`), JavaScript automatically wraps it in `Promise.resolve(42)`.
  2. **Rejected:** If an uncaught error is thrown inside the function (or an awaited Promise rejects without being caught), the returned Promise rejects with that error.

### Syntax & Variations

**1. Standard `async` function declaration:**
```javascript
async function demo() {
  return "Hello"; // Returns Promise.resolve("Hello")
}
```

**2. `async` arrow function:**
```javascript
const ar = async () => {
  return "Hello Arrow";
};
```

**3. `async` method inside an object or class:**
```javascript
const api = {
  async fetchData() {
    // code
  },
};
```

---

## `await` Keyword

- The **`await` keyword** is placed directly before a Promise (or any *thenable*) and unwraps its resolved value.
- It can only be used inside an **`async` function** *(or at the top level of an ES Module using `<script type="module">`)*.
- **Non-blocking Pause:** When JavaScript encounters `await`, it **pauses only the `async` function** and yields control back to the Call Stack so the rest of the program (UI rendering, event listeners, synchronous code) continues running without freezing.
- Once the awaited Promise settles:
  - If **Fulfilled**, `await` returns the resolved value and resumes the function.
  - If **Rejected**, `await` throws the rejection error (which can be caught with `try...catch`).

### Example: Fetching Data with `async` / `await`
```javascript
async function display() {
  let data1 = await window.fetch("https://fakestoreapi.com");
  let res1 = await data1.json();
  console.log(res1);
}

display();
```

---

## Error Handling (`try...catch...finally`)

Because `await` throws an error when a Promise rejects, always wrap `await` calls inside a **`try...catch`** block (or attach `.catch()` when calling the `async` function).

```javascript
async function getProducts() {
  try {
    const response = await fetch("https://fakestoreapi.com");

    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }

    const products = await response.json();
    console.log("Products:", products);
  } catch (error) {
    console.error("Failed to fetch products:", error.message);
  } finally {
    console.log("Request finished (cleanup runs either way).");
  }
}

getProducts();
```

---

## Sequential vs. Parallel Execution (Interview Essential)

A common mistake in interviews is awaiting independent Promises one after another when they could run concurrently.

### 1. Sequential (`await` one by one — Slower)
```javascript
// Total time = time(user) + time(posts)
async function loadSequential() {
  const user = await fetch("/api/user").then((r) => r.json());
  const posts = await fetch("/api/posts").then((r) => r.json()); // Waits for user first
  return { user, posts };
}
```

### 2. Parallel (`Promise.all()` — Faster)
```javascript
// Total time = max(time(user), time(posts))
async function loadParallel() {
  const [user, posts] = await Promise.all([
    fetch("/api/user").then((r) => r.json()),
    fetch("/api/posts").then((r) => r.json()),
  ]);
  return { user, posts };
}
```

> [!TIP] Under the Hood: Event Loop & Microtask Queue
> - Code **before** the first `await` inside an `async` function runs **synchronously** (immediately).
> - Everything **after** `await` is scheduled onto the **Microtask Queue** once the awaited Promise settles—behaving identically to `.then()`.

