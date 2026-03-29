# Variables & Constants

In Versy, storing and managing data is designed to be explicit and readable. You have two ways to declare data: **Mutable** (can change) and **Immutable** (fixed).

---

## Keywords

| Keyword | Type | Description |
| :--- | :--- | :--- |
| `var` | Variable | A value that can be reassigned later in the code. |
| `const` | Constant | A "read-only" value that must be initialized immediately and cannot be changed. |

---

## Declaration Syntax

The syntax follows a clear pattern:
`keyword name: type = value;`

### 1. Variables (`var`)
Use `var` when you expect the data to update during the program's execution, such as a counter or a user's input.

```rust
var score: int = 0;
score = 10;
score = score + 5;
```