# Data Types

Versy is a **statically-typed** language. This means every variable and constant must have a defined type, allowing the compiler to catch errors before your program even runs.

---

## The Builtin Core Types

Versy focuses on the most essential data types to keep the language simple and powerful.

| Type | Description | Range / Format | Example |
| :--- | :--- | :--- | :--- |
| `int` | Whole numbers | from -2,147,483,648 to 2,147,483,647 | `var x: int = 42;` |
| `decimal` | High-precision numbers | Supports fractions and large decimals | `const pi: decimal = 3.14159;` |
| `string` | Text sequences | Characters wrapped in `" "` | `var name: string = "M4nd3l";` |
| `bool` | Logical values | `true` or `false` | `var isOpen: bool = true;` |
| `char` | Character| Single chars wrapped in `' '` | `var l: char = 'l';` |
| `object` | Anything | - | `var unknown: object = 'l';` | 

---

## Numeric Types

### Integers (`int`)
Used for counting, indexing, or any math where fractions aren't needed.
```rust
var apples: int = 5;
var negativeNum: int = -100;
```

-----

### Decimals (`decimal`)
Used for measurements, currency, or scientific calculations.<br> Versy treats decimals with high precision to avoid common floating-point errors.
```rust
var price: decimal = 19.99;
var result: decimal = 0.0001;
```
Here is the raw Markdown for your **`Types.md`** file. I've organized it to show how Versy handles data clearly and strictly.

-----

## Text (`string`)
Strings are used to store text. In Versy, strings are UTF-8 compatible, meaning they support emojis and special characters.
```rust
var greeting: string = "Hello, World!";
var empty: string = ""; // An empty string
```

-----

## Booleans (`bool`)

Booleans represent a binary state: either `true` or `false`. They are the foundation of logic and control flow.

```rust
var isRunning: bool = true;
var isFinished: bool = false;

// Often used with comparisons
var canAccess: bool = userAge >= 18;
```

-----

## Type Safety & Conversions
Versy is strict about types. You cannot assign a value of one type to a variable of another type without causing a compiler error.
You can convert values between compatable types (ex. `decimal` to `int`)
```rust
var age: int = 25;
// age = "Twenty-five"; // ERROR: Cannot assign 'string' to 'int'
const pi: decimal = 3.14159;
var intpi: int = (int) pi;
```

---

## Arrays
Used for storing multiple values in one variable.
```rust
var prices: decimal[] = new decimal[6]; // 6 is the size of the array of decimals
prices[0] = 1.31; // This indicates that he first value in the array will be 1.31
prices = [1.31, 1.32, 1.33, 1.34, 1.35, 1.36]; // You can also initialize arrays with this syntax
```
Later in this wiki, you will be able to loop through arrays by using their .Length property.

---

## Casting
Versy uses a special way to cast values:
```rust
var pi_decimal: decimal = 3.14159;
var pi_integer: int = => int, pi_decimal
```
The structure to cast values is: `=> dataType, value`
There are special cases though:
* `string` to `int`: `var integer: int = versy.toInt("5");`
* `string` to `decimal`: `var decimalNumber: decimal = versy.toDecimal("5.55");`