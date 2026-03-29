# Versy Language Basics

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/m4nd3l/VersyCompiler/releases)
[![Language](https://img.shields.io/badge/language-Versy-purple.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/m4nd3l/VersyCompiler/blob/main/LICENSE)

Welcome to the Versy basics guide. Versy is designed to be **intuitive**, removing the "ceremony" of traditional languages like C# or Java.

---

## The Entry Point: No Main Method
In many languages, you need a `static void Main()` or a `public class Program` just to print "Hello World".<br>
**In Versy, there is no Main method.** The compiler reads your file from top to bottom and executes the code exactly as it is written.

### Example: java vs. Versy

**Standard Java Approach:**
```java
import java.lang.System;

class Main {
    public static void Main(String args[]) {
        System.out.println("Hello World");
    }
}
```
**Versy Approach:**
```rust
versy.println("Hello World");
```
## Execution Rules

1.  **Sequential Flow:** The compiler reads and executes code from top to bottom.
2.  **Global Scope:** Variables declared at the top level are available to the rest of the script following their declaration.
3.  **Implicit Entry:** The entire file acts as the "Body" of your application.
4.  **Clean Exit:** Once the last line of the file is reached, the program terminates naturally.

-----

## Next Steps

To dive deeper into the language specifications, check out the following guides:

  * [Variables & Constants](https://github.com/m4nd3l/VersyCompiler/wiki/Variables-&-Constants)
  * [Data Types](https://github.com/m4nd3l/VersyCompiler/wiki/Data-Types)
  * [Arithmetic Operators](https://github.com/m4nd3l/VersyCompiler/wiki/Arithmetic-Operators)
<!-- end list -->

You can find everything in the sidebar, which contains all of the articles.
