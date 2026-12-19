# C Programming

# Identifiers in C

## What are Identifiers in C?

In C programming, identifiers are names used for variables, functions, structures, arrays, and other user-defined elements.

Identifiers are created so they can be referenced and used throughout a program.

### Example

```c
// Creating a variable
int var = 10;

// Creating a function
void func() {}
```

Here, `var` and `func` are identifiers.

---

## Rules for Naming Identifiers in C

The following rules must be followed when creating identifiers in C:

1. Identifiers can contain uppercase letters (`A-Z`), lowercase letters (`a-z`), digits (`0-9`), and underscores (`_`).
2. The first character must be a letter or an underscore.
3. Identifiers are case-sensitive.
4. Identifiers cannot be C keywords such as `int`, `return`, etc.

---

## Naming Conventions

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

## What are Keywords in C?

Keywords are reserved words that have predefined meanings recognized by the compiler and are part of the C language syntax.

They cannot be used as identifiers.

---

## Important Points

1. Keywords are reserved words and cannot be used as identifiers.
2. C is case-sensitive, so `if` and `IF` are treated as different tokens.
3. The number of keywords depends on the C standard version.
4. ANSI C (C89/C90) contains 32 keywords.
5. Modern C standards such as C99, C11, and C23 introduce additional keywords.

---

## Common C Keywords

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

### Key Points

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

- `marks` is created first and assigned a value later.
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

The `sizeof()` operator is used to determine the memory occupied by a variable in bytes.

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
3. `%zu` is used because `sizeof()` returns a value of type `size_t`.

---

# Data Types in C

Data types tell C what kind of data a variable will store.

Every variable must have a data type.

A data type determines:

- The amount of memory allocated.
- The range of values that can be stored.
- The operations that can be performed on the variable.

A data type tells the compiler how a variable should be stored and handled.

---

# Classification of Data Types in C

Data types in C are broadly classified into three categories:

1. Primitive Data Types
2. Derived Data Types
3. User-Defined Data Types

---

# Primitive Data Types

Primitive data types are the basic built-in data types used to store simple values.

## Integer (`int`)

Stores whole numbers.

### Example

```c
int age = 20;
printf("%d", age);
```

### Key Points

1. Stores whole numbers.
2. Size: Usually 4 bytes.
3. Format specifier: `%d`.

---

## Character (`char`)

Stores a single character.

### Example

```c
char grade = 'A';
printf("%c", grade);
```

### Key Points

1. Stores a single character.
2. Size: Usually 1 byte.
3. Format specifier: `%c`.

---

## Float (`float`)

Stores decimal numbers.

### Example

```c
float price = 12.45;
printf("%f", price);
```

### Key Points

1. Stores decimal values.
2. Size: Usually 4 bytes.
3. Format specifier: `%f`.

---

## Double (`double`)

Stores decimal numbers with higher precision than `float`.

### Example

```c
double value = 1.4521;
printf("%lf", value);
```

### Key Points

1. More precise than `float`.
2. Size: Usually 8 bytes.
3. Format specifier: `%lf`.

---

## Void (`void`)

Represents the absence of a value.

### Example

```c
void greet() {
    printf("Hello");
}
```

### Key Points

1. Represents an empty type.
2. Used for functions that return nothing.
3. Used with generic pointers (`void *`).

---

# Derived Data Types

Derived data types are created from primitive data types.

## Arrays

An array stores multiple values of the same data type.

### Example

```c
int arr[5] = {10, 20, 30, 40, 50};

printf("%d", arr[0]);
```

### Key Points

1. Stores multiple values.
2. Elements are stored in order.
3. Indexing starts at `0`.

---

## Pointers

A pointer stores the memory address of a variable.

### Example

```c
int x = 10;
int *ptr = &x;

printf("%d", *ptr);
```
### Key Points

1. `&` gets the memory address of a variable.
2. `*`*accesses the value stored at that address.
3. Used extensively in memory management and advanced C programming.

---

## Functions

Functions perform specific tasks.

### Example

```c
int add(int a, int b) {
*   return a + b;
}
```

### Output
```text
30
```

When called as:

```c
add(10, 20);
```

### Key Points

1. Functions contain reusable code.
2. They can accept parameters.
3. They can return values.

---

# User-Defined Data Types

User-defined data types allow programmers to create custom data structures.

## Structure (`struct`)

A structure groups different types of data together.

### Example

```c
struct Student {
    char name[20];
    int age;
};
```

### Key Points

1. Can store different data types together.
2. Useful for representing real-world objects.

---

## Union (`union`)

A union allows multiple members to share the same memory.

### Example

```c
union Data {
    int i;
    float f;
};
```

### Key Points

1. All members share the same memory location.
2. Only one member should contain a meaningful value at a time.

---

## Enumeration (`enum`)

An enumeration creates a set of named integer constants.

### Example

```c
enum Day {
    MON, TUE, WED, THU, FRI, SAT, SUN
};
```

### Key Points

1. Improves code readability.
2. Constants start from `0` by default.

---

# Quick Summary

| Category | Types |
|-----------|---------|
| **Primitive** | `int`, `char`, `float`, `double`, `void` |
| **Derived** | Arrays, Pointers, Functions |
| **User-Defined** | `struct`, `union`, `enum` |

---

# Easy Way to Remember

- **Primitive** → Basic building blocks.
- **Derived** → Made from primitive data types.
- **User-Defined** → Created by the programmer.

---

# Size of Data Types in C

The size of a data type tells us how much memory it uses.

### Key Points

1. Different computers may store data types using different amounts of memory.
2. The `sizeof()` operator is used to find the size of a data type or variable.
3. Size is measured in bytes.

### Example

```c
#include <stdio.h>

int main() {

    printf("Size of int: %zu\n", sizeof(int));
    printf("Size of char: %zu\n", sizeof(char));
    printf("Size of float: %zu\n", sizeof(float));
    printf("Size of double: %zu\n", sizeof(double));

    return 0;
}
```

### Typical Output

```text
Size of int: 4
Size of char: 1
Size of float: 4
Size of double: 8
```

### Explanation

1. `sizeof()` returns the memory occupied by a data type or variable.
2. The result is measured in bytes.
3. `char` always occupies 1 byte.
4. The sizes of `int`, `float`, and `double` may vary depending on the system and architecture.

### Common Sizes

| Data Type | Typical Size |
|------------|-------------|
| `char` | 1 byte |
| `int` | 4 bytes |
| `float` | 4 bytes |
| `double` | 8 bytes |

### Key Takeaway

Use `sizeof()` whenever you want to know how much memory a data type or variable occupies on your system.

# Operators in C

Operators are special symbols used to perform operations on variables, constants, and expressions.

They form the foundation of programming by enabling arithmetic calculations, comparisons, logical decisions, memory access, and bit-level manipulations.

## Key Points

1. Operators help us perform calculations and make decisions in programs.
2. C provides different types of operators such as:
   - Arithmetic Operators
   - Relational Operators
   - Logical Operators
   - Assignment Operators
   - Bitwise Operators
   - Special Operators

---

## Types of Operators Based on Operands

Operators can be classified based on the number of operands they work with.

| Type | Meaning | Example |
| :--- | :--- | :--- |
| Unary | Works on one operand | `++a`, `--a` |
| Binary | Works on two operands | `a + b` |
| Ternary | Works on three operands | `condition ? x : y` |

---

# Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations on numbers.

They perform basic operations such as addition, subtraction, multiplication, division, and modulus.

They work with both integers and decimal numbers and can be binary or unary.

### Example

```c
int sum = 10 + 20;
printf("%d", sum);
```

### Output

```text
30
```

---

## Types of Arithmetic Operators

Arithmetic operators are divided into:

1. Binary Arithmetic Operators
2. Unary Arithmetic Operators

---

### Binary Arithmetic Operators

Binary operators work on two operands.

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus (Remainder) | `a % b` |

### Example

```c
#include <stdio.h>

int main(void) {
    int a = 10;
    int b = 4;

    printf("%d\n", a + b);
    printf("%d\n", a - b);
    printf("%d\n", a * b);
    printf("%d\n", a / b);
    printf("%d\n", a % b);

    return 0;
}
```

### Output

```text
14
6
40
2
2
```

---

### Unary Arithmetic Operators

Unary operators work on one operand.

| Operator | Meaning |
| :--- | :--- |
| `++` | Increment by 1 |
| `--` | Decrement by 1 |
| `+` | Unary Plus |
| `-` | Unary Minus |

### Example

```c
int a = 10;

a++;
printf("%d\n", a);

a--;
printf("%d\n", a);

printf("%d\n", +a);
printf("%d\n", -a);
```

### Output

```text
11
10
10
-10
```

### Key Points

- `a++` increases `a` by 1.
- `a--` decreases `a` by 1.
- `+a` returns the value unchanged.
- `-a` returns the negative value.

---

### Prefix vs Postfix

#### Postfix

```c
int a = 10;
int x = a++;
```

### Result

```text
a = 11
x = 10
```

**Use the value first, then increase it.**

#### Prefix

```c
int a = 10;
int x = ++a;
```

### Result

```text
a = 11
x = 11
```

**Increase the value first, then use it.**

### Easy Trick

1. `a++` → Use, then Change
2. `++a` → Change, then Use

---

### Multiple Operators in One Expression

An expression can contain multiple operators.

C follows **operator precedence** to determine which operation is performed first.

### Example

```c
int result;

result = 10 * 20 + 15 / 5;

printf("%d", result);
```

### Output

```text
203
```

### Explanation

C evaluates:

```c
(10 * 20) + (15 / 5)
```

Step by step:

```text
10 * 20 = 200
15 / 5  = 3
200 + 3 = 203
```

Multiplication (`*`) and Division (`/`) are performed before Addition (`+`) and Subtraction (`-`).

---

# Relational Operators in C

Relational operators are used to compare two values or expressions and determine the relationship between them.

They are commonly used in decision-making statements such as `if`, `if-else`, `for`, and `while`.

The result is always:

- `1` → True
- `0` → False

---

## Types of Relational Operators

There are six relational operators in C.

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `==` | Equal To | `a == b` |
| `!=` | Not Equal To | `a != b` |
| `>` | Greater Than | `a > b` |
| `<` | Less Than | `a < b` |
| `>=` | Greater Than or Equal To | `a >= b` |
| `<=` | Less Than or Equal To | `a <= b` |

---

### 1. Equal To (`==`)

Checks whether two values are equal.

#### Example

```c
5 == 5
```

#### Result

```text
True (1)
```

Returns `1` if both values are equal; otherwise returns `0`.

---

### 2. Not Equal To (`!=`)

Checks whether two values are different.

#### Example

```c
5 != 5
```

#### Result

```text
False (0)
```

Returns `1` if the values are different; otherwise returns `0`.

---

### 3. Greater Than (`>`)

Checks if the left value is greater than the right value.

#### Example

```c
6 > 5
```

#### Result

```text
True (1)
```

---

### 4. Less Than (`<`)

Checks if the left value is less than the right value.

#### Example

```c
6 < 5
```

#### Result

```text
False (0)
```

---

### 5. Greater Than or Equal To (`>=`)

Checks if the first value is greater than or equal to the second value.

#### Example

```c
5 >= 5
```

#### Result

```text
True (1)
```

---

### 6. Less Than or Equal To (`<=`)

Checks if the first value is less than or equal to the second value.

#### Example

```c
5 <= 5
```

#### Result

```text
True (1)
```

---

## Example Program

```c
#include <stdio.h>

int main() {

    int a = 10;
    int b = 4;

    printf("%d\n", a > b);
    printf("%d\n", a < b);
    printf("%d\n", a >= b);
    printf("%d\n", a <= b);
    printf("%d\n", a == b);
    printf("%d\n", a != b);

    return 0;
}
```

### Output

```text
1
0
1
0
0
1
```

### Explanation

For:

```text
a = 10
b = 4
```

```text
10 > 4  → True (1)
10 < 4  → False (0)
10 >= 4 → True (1)
10 <= 4 → False (0)
10 == 4 → False (0)
10 != 4 → True (1)
```

---

## Using Relational Operators in if Statements

```c
int age = 18;

if (age >= 18)
{
    printf("Adult");
}
```

### Output

```text
Adult
```

The condition is true because `18 >= 18`.

---

## Advantages of Relational Operators

- Used to compare values.
- Help programs make decisions.
- Used in `if` and `if-else` statements.
- Used in loops (`for`, `while`, and `do-while`).
- Return simple results (`1` or `0`).
- Make code easier to read and understand.

---

# Logical Operators in C

Logical operators are used to combine conditions or reverse conditions.

They return:

- `1` → True
- `0` → False

## Key Points

1. Used with conditions.
2. Commonly used in `if`, `if-else`, and `while` statements.
3. C provides three logical operators:
   - Logical AND (`&&`)
   - Logical OR (`||`)
   - Logical NOT (`!`)

---

## Logical AND (`&&`)

The AND operator returns true only when **both conditions are true**.

### Syntax

```c
condition1 && condition2
```

### Example

```c
int age = 20;
int hasID = 1;

if (age >= 18 && hasID)
{
    printf("Eligible to enter");
}
```

### Output

```text
Eligible to enter
```

Both conditions are true, so the result is true.

---

## Logical OR (`||`)

The OR operator returns true if **at least one condition is true**.

### Syntax

```c
condition1 || condition2
```

### Example

```c
int marks = 45;
int sportsQuota = 1;

if (marks >= 60 || sportsQuota)
{
    printf("Eligible for admission");
}
```

### Output

```text
Eligible for admission
```

One condition is true, so the result is true.

---

## Logical NOT (`!`)

The NOT operator reverses a condition.

### Syntax

```c
!(condition)
```

### Example

```c
int isLoggedIn = 0;

if (!isLoggedIn)
{
    printf("Please log in");
}
```

### Output

```text
Please log in
```

### Explanation

```text
isLoggedIn = 0 (False)
!False = True
```

---

## Truth Table

| A | B | A && B | A \|\| B | !A |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

---

## Short-Circuit Evaluation

C sometimes skips unnecessary checks.

### With AND (`&&`)

If the first condition is false, C stops checking.

#### Example

```c
if (0 && 10 > 5)
{
    printf("True");
}
```

The second condition is never checked because the first condition is already false.

---

### With OR (`||`)

If the first condition is true, C stops checking.

#### Example

```c
if (1 || 10 > 5)
{
    printf("True");
}
```

The second condition is never checked because the first condition is already true.

---

## Logical vs Bitwise Operators

| Logical Operators | Bitwise Operators |
| :--- | :--- |
| Work with conditions | Work with bits |
| Return `0` or `1` | Return an integer value |
<<<<<<< HEAD
=======
| `&&`, `|| `!` | `&`, `|`, `^`, `~`, `<<`, `>>` |
>>>>>>> 28435c1 (Added bitwise and assignment operators along with brief intro of other useful ones)
| Use short-circuit evaluation | Evaluate both operands |

# Bitwise Operators in C

Bitwise operators work directly on the binary representation of integer values, performing operations bit by bit instead of on whole numbers.

These operators are commonly used in low-level programming, optimization, and embedded systems.

## Key Points

- Work with integer data types such as `int`, `char`, `short`, and `long`.
- Help manipulate individual bits of a number.
- Used for fast operations like shifting, setting, clearing, and checking bits.
- Operate on the binary representation of numbers rather than the numbers themselves.

### Example

```c
int a = 5; // Binary: 0101
int b = 3; // Binary: 0011

int result = a & b;
```

Here, the Bitwise AND operator (`&`) performs a bit-by-bit AND operation.

---

## Types of Bitwise Operators in C

There are six bitwise operators in C.

| Operator | Name |
| :--- | :--- |
| `&` | Bitwise AND |
| `|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left Shift |
| `>>` | Right Shift |

---

### 1. Bitwise AND (`&`)

The Bitwise AND operator compares corresponding bits of two numbers. A bit in the result is set to `1` only when both bits are `1`; otherwise, it is set to `0`.

#### Easy Rule

```text
1 & 1 = 1
1 & 0 = 0
0 & 1 = 0
0 & 0 = 0
```

---

### 2. Bitwise OR (`|`)

The Bitwise OR operator compares corresponding bits of two numbers. A bit in the result is set to `1` if at least one of the corresponding bits is `1`; otherwise, it is set to `0`.

#### Easy Rule

```text
1 | 1 = 1
1 | 0 = 1
0 | 1 = 1
0 | 0 = 0
```

---

### 3. Bitwise XOR (`^`)

The Bitwise XOR (Exclusive OR) operator compares corresponding bits of two numbers. A bit in the result is set to `1` when the corresponding bits are different; otherwise, it is set to `0`.

#### Easy Rule

```text
1 ^ 1 = 0
1 ^ 0 = 1
0 ^ 1 = 1
0 ^ 0 = 0
```

#### Easy Memory Trick

```text
Same = 0
Different = 1
```

---

### 4. Bitwise NOT (`~`)

The Bitwise NOT operator works on a single operand and reverses every bit. It changes all `1`s to `0`s and all `0`s to `1`s.

#### Easy Rule

```text
~1 = 0
~0 = 1
```

---

### 5. Left Shift (`<<`)

The Left Shift operator moves all bits of a number to the left by a specified number of positions. Empty positions on the right are filled with `0`s.

#### Easy Rule

```text
a << n = a × 2ⁿ
```

#### Example

```c
5 << 2 = 20;
```

---

### 6. Right Shift (`>>`)

The Right Shift operator moves all bits of a number to the right by a specified number of positions. For positive numbers, empty positions on the left are usually filled with `0`s.

#### Easy Rule

```text
a >> n = a ÷ 2ⁿ
```

#### Example

```c
16 >> 2 = 4;
```

---

# Assignment Operators in C

Assignment operators are used to assign values to variables.

The left operand is the variable, and the right operand is the value being assigned.

The value on the right should be compatible with the variable's data type.

### Example

```c
#include <stdio.h>

int main() {

    int a = 10;

    printf("%d", a);

    return 0;
}
```

### Output

```text
10
```

### Explanation

The assignment operator (`=`) assigns the value `10` to the variable `a`.

---

# Compound Assignment Operators

Compound assignment operators combine an operation and an assignment in a single statement.

Instead of writing:

```c
a = a + 5;
```

we can write:

```c
a += 5;
```

This makes code shorter and easier to read.

---

## Compound Assignment Operators Table

| Operator | Meaning | Equivalent To |
| :--- | :--- | :--- |
| `+=` | Add and Assign | `a = a + b` |
| `-=` | Subtract and Assign | `a = a - b` |
| `*=` | Multiply and Assign | `a = a * b` |
| `/=` | Divide and Assign | `a = a / b` |
| `%=` | Modulus and Assign | `a = a % b` |
| `&=` | Bitwise AND and Assign | `a = a & b` |
| `|=` | Bitwise OR and Assign | `a = a \| b` |
| `^=` | Bitwise XOR and Assign | `a = a ^ b` |
| `<<=` | Left Shift and Assign | `a = a << b` |
| `>>=` | Right Shift and Assign | `a = a >> b` |

---

### 1. Addition Assignment (`+=`)

Adds a value and stores the result.

```c
a += 3;
```

Equivalent to:

```c
a = a + 3;
```

---

### 2. Subtraction Assignment (`-=`)

Subtracts a value and stores the result.

```c
a -= 2;
```

Equivalent to:

```c
a = a - 2;
```

---

### 3. Multiplication Assignment (`*=`)

Multiplies a value and stores the result.

```c
a *= 5;
```

Equivalent to:

```c
a = a * 5;
```

---

### 4. Division Assignment (`/=`)

Divides a value and stores the result.

```c
a /= 2;
```

Equivalent to:

```c
a = a / 2;
```

---

### 5. Modulus Assignment (`%=`)

Finds the remainder and stores the result.

```c
a %= 5;
```

Equivalent to:

```c
a = a % 5;
```

---

### 6. Bitwise AND Assignment (`&=`)

Performs a bitwise AND operation and stores the result.

```c
a &= b;
```

Equivalent to:

```c
a = a & b;
```

---

### 7. Bitwise OR Assignment (`|=`)

Performs a bitwise OR operation and stores the result.

```c
a |= b;
```

Equivalent to:

```c
a = a | b;
```

---

### 8. Bitwise XOR Assignment (`^=`)

Performs a bitwise XOR operation and stores the result.

```c
a ^= b;
```

Equivalent to:

```c
a = a ^ b;
```

---

### 9. Left Shift Assignment (`<<=`)

Shifts bits to the left and stores the result.

```c
a <<= 2;
```

Equivalent to:

```c
a = a << 2;
```

---

### 10. Right Shift Assignment (`>>=`)

Shifts bits to the right and stores the result.

```c
a >>= 2;
```

Equivalent to:

```c
a = a >> 2;
```

---

# Other Operators in C

Apart from the operators discussed above, C provides several special-purpose operators.

---

## 1. sizeof Operator

The `sizeof` operator is used to determine the size of a variable or data type in bytes.

### Syntax

```c
sizeof(operand)
```

### Example

```c
sizeof(int)
```

---

## 2. Comma Operator (`,`)

The comma operator evaluates the first expression, discards its result, and then evaluates the second expression.

### Syntax

```c
operand1, operand2
```

---

## 3. Conditional Operator (`?:`)

The conditional operator is the only ternary operator in C. It is often used as a shorter alternative to `if-else`.

### Syntax

```c
condition ? expression1 : expression2;
```

### Meaning

- If the condition is true, `expression1` is executed.
- If the condition is false, `expression2` is executed.

---

## 4. Dot (`.`) and Arrow (`->`) Operators

These operators are used to access members of structures and unions.

### Dot Operator (`.`)

Used with an actual structure variable.

```c
student.age
```

### Arrow Operator (`->`)

Used with a pointer to a structure.

```c
studentPtr->age
```

### Syntax

```c
structure_variable.member;

structure_pointer->member;
```

---

## 5. Cast Operator

A cast operator converts one data type into another.

### Syntax

```c
(new_type) operand;
```

### Example

```c
(int)2.5
```

Result:

```text
2
```

---

## 6. Address-of (`&`) and Dereference (`*`) Operators

These operators are commonly used with pointers.

### Address-of Operator (`&`)

Returns the memory address of a variable.

```c
&x
```

### Dereference Operator (`*`)

Accesses the value stored at a memory address.

```c
*ptr
```




