# C Programming

# Identifiers in C

## 1. What are Identifiers in C?

In C programming, identifiers are the names used for variables, functions, structures, arrays, and other user-defined elements.

Identifiers are created so they can be referenced throughout a program.

### Example

```c
// Creating a variable
int var = 10;

// Creating a function
void func() {}
```

Here, `var` and `func` are identifiers.

---

## 2. Rules for Naming Identifiers in C

The following rules must be followed when creating identifiers in C:

1. Identifiers can contain uppercase letters (`A-Z`), lowercase letters (`a-z`), digits (`0-9`), and underscores (`_`).
2. The first character must be a letter or an underscore.
3. Identifiers are case-sensitive.
4. Identifiers cannot be C keywords such as `int`, `return`, etc.

---

## 3. Naming Conventions

Naming conventions are not strict rules in C, but they help make code more readable and easier to understand.

### For Variables

1. Use camelCase for variable names (e.g., `frequencyCount`, `userName`).
2. Constants can use `UPPER_SNAKE_CASE` (e.g., `MAX_SIZE`, `PI`).
3. Start variable names with a lowercase letter.
4. Use meaningful and descriptive names.

### For Functions

1. Use camelCase for function names (e.g., `getName()`, `countFrequency()`).
2. Function names should be verbs or verb phrases that describe the action they perform.
3. Use meaningful and descriptive names.

---

# Keywords in C

## 1. What are Keywords in C?

Keywords are reserved words that have predefined meanings recognized by the compiler and are part of the C language syntax.

They cannot be used as identifiers.

---

## 2. Important Points

1. Keywords are reserved words and cannot be used as identifiers.
2. C is case-sensitive, so `if` and `IF` are treated as different tokens.
3. The number of keywords depends on the C standard version.
4. ANSI C (C89/C90) contains 32 keywords.
5. Modern C standards such as C99, C11, and C23 introduce additional keywords.

---

## 3. Common C Keywords

### Data Type Keywords

Used to declare variables and define the type of data they can store.

| Keyword | Usage |
|----------|----------|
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
|----------|----------|
| `if` | Executes code when a condition is true. |
| `else` | Executes code when an `if` condition is false. |
| `switch` | Selects one block from multiple choices. |
| `case` | Defines a branch inside a `switch` statement. |
| `default` | Executes when no case matches. |
| `for` | Creates a `for` loop. |
| `while` | Creates a `while` loop. |
| `do` | Creates a `do-while` loop. |
| `break` | Terminates a loop or `switch` statement. |
| `continue` | Skips the current loop iteration. |
| `goto` | Transfers control to a labeled statement. |
| `return` | Exits a function and optionally returns a value. |

### Storage Class Keywords

Used to define the scope, lifetime, and visibility of variables.

| Keyword | Usage |
|----------|----------|
| `auto` | Declares an automatic local variable. |
| `register` | Requests storage in a CPU register. |
| `static` | Preserves a variable's value between function calls. |
| `extern` | Refers to a variable defined elsewhere. |

### User-Defined Type Keywords

Used to create custom data types.

| Keyword | Usage |
|----------|----------|
| `struct` | Defines a structure. |
| `union` | Defines a union. |
| `enum` | Defines an enumeration. |
| `typedef` | Creates an alias for an existing data type. |

### Qualifier Keywords

Used to modify the behavior of variables.

| Keyword | Usage |
|----------|----------|
| `const` | Makes a variable read-only. |
| `volatile` | Indicates that a variable may change unexpectedly. |
| `restrict` | Specifies exclusive access to an object through a pointer (C99). |

### Memory Management and Utility Keywords

Used for low-level programming and compiler-related operations.

| Keyword | Usage |
|----------|----------|
| `sizeof` | Returns the size (in bytes) of a data type or variable. |

---

# Variables in C

Variables are containers used to store data in a program. Each variable has a data type that determines the values it can store and the operations that can be performed on it.

- The value of a variable can be changed during program execution.
- A variable can only be used within its scope (the area where it is accessible).
- Local variables should be assigned a value before they are used.

### Example

```c
#include <stdio.h>

int main(void) {
    // Declaring and initializing variables
    int age = 20;
    float height = 5.7f;
    char grade = 'A';

    // Accessing variables
    printf("Age: %d\n", age);
    printf("Height: %.1f\n", height);
    printf("Grade: %c\n", grade);

    // Updating a variable
    age += 1;
    printf("Updated Age: %d\n", age);

    return 0;
}
```

### Output

```text
Age: 20
Height: 5.7
Grade: A
Updated Age: 21
```

### Explanation

- `age`, `height`, and `grade` store integer, floating-point, and character values respectively.
- `printf()` displays their values using appropriate format specifiers.
- `%.1f` displays a floating-point value with one digit after the decimal point.
- `age += 1` increases the value of `age` by one.

---

# Variable Declaration

A declaration creates a variable and tells C what type of data it will store.

### Syntax

```c
dataType variableName;
```

### Example

```c
int count;
```

Here, `count` is a variable declared using the `int` data type.

---

# Variable Initialization

Initialization means assigning a value to a variable when it is created.

### Syntax

```c
dataType variableName = value;
```

### Example

```c
int age = 20;
```

Here, `age` is a variable of type `int` initialized with the value `20`.

---

# Declaration vs Initialization

```c
int marks;      // Declaration
marks = 90;     // Assignment

int score = 85; // Declaration + Initialization
```

- `marks` is created first, then assigned a value later.
- `score` is created and initialized at the same time.

---

# Rules for Naming Variables

Variable names must follow the rules for valid C identifiers.

1. Use letters, digits, and underscores (`_`).
2. Cannot start with a digit.
3. Cannot use C keywords (`int`, `return`, `while`, etc.).
4. Names are case-sensitive (`age` and `Age` are different).
5. Cannot contain spaces or special characters.

### Good Examples

```c
studentAge
totalMarks
employeeSalary
```

---

# Memory Allocation of Variables

Each variable uses some memory. The amount of memory used depends on its data type.

The `sizeof` operator is used to determine the memory occupied by a variable in bytes.

### Example

```c
#include <stdio.h>

int main(void) {
    int num = 20;

    printf("The variable is %zu bytes\n", sizeof(num));

    return 0;
}
```

### Output

```text
The variable is 4 bytes
```

### Explanation

1. `num` is an integer variable initialized with the value `20`.
2. `sizeof(num)` returns the size of `num` in bytes.
3. `%zu` is used to print the result because `sizeof` returns a value of type `size_t`.