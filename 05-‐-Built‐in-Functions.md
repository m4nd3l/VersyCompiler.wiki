# Built-in Functions

Versy offers lots of built-in functions to help you with the development of your project.

---

## Built-in Functions

All built-in functions are under the `versy` member, so to access them you must write `versy.name(params);`
| Name | Description | Parameters | Returns | Example | Returned |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `println` | Prints creating a new line | `text: string` | `void` | `versy.println("Hello");` | - |
| `print` | Prints without creating a new line | `text: string`| `void` | `versy.print("Hello");` | - |
| `read` | Reads the user input | - | `string` | `var input: string = versy.read();` | What the user wrote |
| `toInt` | Transforms a `string` into an `int` | `integer: string` | `int` | `versy.toInt("5");` | 5 |
| `toDecimal` | Transforms a `string` into a `decimal` | `decimalNumber: string` | `decimal` | `versy.toDecimal("5.5");` | 5.5 |
| `toLower` | Lowers all the characters of a string | `toLower: string` | `string` | `versy.toLower("HELLO WORLD!");` | "hello world!" |
| `toUpper` | Uppers all the characters of a string | `toUpper: string` | `string` | `versy.toUpper("hello world!");` | "HELLO WORLD!" |