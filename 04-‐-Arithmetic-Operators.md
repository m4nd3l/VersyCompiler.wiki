# Arithmetic Operators

Versy allows you to perform mathematical operations using a clean and intuitive syntax. These operators work primarily with `int` and `decimal` types.

---

## Basic Arithmetic

| Operator | Name | Description | Example | Result |
| :---: | :--- | :--- | :--- | :--- |
| `+` | Addition | Adds two values together. | `10 + 5` | `15` |
| `-` | Subtraction | Subtracts the right value from the left. | `20 - 8` | `12` |
| `*` | Multiplication | Multiplies two values. | `4 * 3` | `12` |
| `/` | Division | Divides the left value by the right. | `10 / 2` | `5` |
| `%` | Module | Gives the rest of the division. | `10 % 3` | `1` |
| `^` | Power | Raises the left value to the power of the right. | `2 ^ 3` | `8` |

---

## The Power Operator (`^`)

Unlike many C-style languages that use `Math.Pow()` or `**`, Versy simplifies exponentiation with the `^` symbol. This makes scientific and geometric formulas much easier to write.

```rust
var radius: int = 5;
const pi: decimal = 3.14;

// Calculating the area of a circle: πr²
var area: decimal = pi * (radius ^ 2);
```

-----

## Compound Assignment (Planned)

Instead of writing long assignment expressions like 
```rust
var index: int = 0;
index = index + 1;
```

You can use these:
  * `+=`: Add and assign
  * `-=`: Subtract and assign
  * `*=`: Multiply and assign
  * `/=`: Divide and assign

```rust
var energy: int = 100;
energy -= 10; // The same as writing energy = energy - 10;
```

----

## Increment & Decrement

Like many programming languages, Versy supports the increment and decrement postfixes:
- `++`: Increments the value of the variable.
- `--`: Decrements the value of the variable. 

```rust
var index: int = 100;
index++; // Now 101, same as writing index += 1;
```

-----

## Division & Types

When performing division, keep the data types in mind:

1.  **Integer Division:** If you divide two `int` values, the result will be an `int` (fractions are dropped).
      * `5 / 2` results in `2`.
2.  **Decimal Division:** If at least one value is a `decimal`, the result will be a `decimal`.
      * `5.0 / 2` results in `2.5`.

-----

## Order of Operations (Precedence)

Versy follows standard mathematical rules (PEMDAS/BODMAS):

1.  **Parentheses** `()`
2.  **Exponents** `^`
3.  **Multiplication & Division** `*`, `/`
4.  **Addition & Subtraction** `+`, `-`

**Example:**

```rust
var result: int = 10 + 5 * 2;   // result is 20
var fixed: int = (10 + 5) * 2;  // result is 30
```