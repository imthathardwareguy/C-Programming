# C Programming

# Identifiers in C

## 1. Identifiers in C

In C programming, identifiers are names used to identify variables, functions, structures, arrays, and other user-defined elements.

These identifiers are created so they can be referenced throughout a program. For example:

```c
// Creating a variable
int var = 10;

// Creating a function
void func() {}
```

Here, `var` and `func` are identifiers.

---

## 2. Rules for Naming Identifiers in C

A set of rules must be followed when creating an identifier in C:

1. Identifiers can contain uppercase letters (`A-Z`), lowercase letters (`a-z`), digits (`0-9`), and underscores (`_`).
2. The first character must be a letter or an underscore.
3. Identifiers are case-sensitive.
4. Identifiers cannot use C keywords such as `int`, `return`, and others.

The image and table below show some valid and invalid identifiers in C.

*Identifier rules image*

---

## 3. Naming Conventions

In C programming, naming conventions are not strict rules, but commonly followed guidelines that improve code readability and maintainability.

Below are some common naming conventions:

### For Variables

1. Use camelCase for variable names (e.g., `frequencyCount`, `userName`).
2. Constants are commonly written in `UPPER_SNAKE_CASE` (e.g., `MAX_SIZE`, `PI`).
3. Start variable names with a lowercase letter.
4. Use meaningful and descriptive names.

### For Functions

1. Use camelCase for function names (e.g., `getName()`, `countFrequency()`).
2. Function names should generally be verbs or verb phrases that describe what the function does.
3. Use meaningful and descriptive names for functions.

---

# Keywords in C

## 1. What are Keywords in C?

Keywords are reserved words with predefined meanings recognized by the compiler and are part of the C language syntax.

They cannot be used as identifiers.

*Keywords image*

---

## 2. Important Points

1. Keywords are reserved words and cannot be used as identifiers.
2. C is a case-sensitive language; `if` and `IF` are treated as different tokens.
3. The number of available keywords depends on the C standard being used.
4. ANSI C (C89/C90) contains 32 keywords.
5. Modern C standards such as C99, C11, and C23 introduce additional keywords.

---

## 3. C Keywords List

The following are some of the most commonly used keywords in C.

### Data Type Keywords

Used to declare variables and define the type of data they can store.

| Keyword | Usage |
| :--- | :--- |
| `char` | Declares a character data type. |
| `int` | Declares an integer data type. |
| `float` | Declares a single-precision floating-point type. |
| `double` | Declares a double-precision floating-point type. |
| `void` | Specifies no value or return type. |
| `short` | Declares a short integer. |
| `long` | Declares a long integer. |
| `signed` | Declares a signed data type. |
| `unsigned` | Declares an unsigned data type. |

### Control Flow Keywords

Used to control the execution flow of a program.

| Keyword | Usage |
| :--- | :--- |
| `if` | Executes code when a condition is true. |
| `else` | Executes code when an `if` condition is false. |
| `switch` | Selects one block from multiple choices. |
| `case` | Defines a branch inside a `switch` statement. |
| `default` | Executes when no case matches. |
| `for` | Creates a `for` loop. |
| `while` | Creates a `while` loop. |
| `do` | Creates a `do-while` loop. |
| `break` | Terminates a loop or switch statement. |
| `continue` | Skips the current loop iteration. |
| `goto` | Transfers control to a labeled statement. |
| `return` | Exits a function and optionally returns a value. |

### Storage Class Keywords

Used to define the scope, lifetime, and visibility of variables.

| Keyword | Usage |
| :--- | :--- |
| `auto` | Declares an automatic local variable. |
| `register` | Requests storage in a CPU register. |
| `static` | Preserves a variable's value between function calls. |
| `extern` | Refers to a variable defined elsewhere. |

### User-Defined Type Keywords

Used to create custom data types.

| Keyword | Usage |
| :--- | :--- |
| `struct` | Defines a structure. |
| `union` | Defines a union. |
| `enum` | Defines an enumeration. |
| `typedef` | Creates an alias for an existing data type. |

### Qualifier Keywords

Used to modify the behavior of variables.

| Keyword | Usage |
| :--- | :--- |
| `const` | Makes a variable read-only. |
| `volatile` | Indicates that a variable may change unexpectedly. |
| `restrict` | Specifies exclusive access to an object through a pointer (C99). |

### Memory Management and Utility Keywords

Used for low-level programming and compiler-specific operations.

| Keyword | Usage |
| :--- | :--- |
| `sizeof` | Returns the size (in bytes) of a data type or variable. |