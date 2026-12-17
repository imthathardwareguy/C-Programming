\# Formatted Input/Output in C



Formatted Input/Output allows programmers to control how data is displayed or read in a C program.



C provides two commonly used functions:



\- `printf()` → Displays formatted output.

\- `scanf()` → Reads formatted input.



Both functions are declared in the `<stdio.h>` header file.



\---



\# 1. The printf() Function



\## What is printf()?



The `printf()` function is used to display formatted output on the screen.



It uses a \*\*format string\*\* that contains ordinary text and optional conversion specifications.



Conversion specifications tell `printf()` how to display values such as integers, floating-point numbers, and characters.



\### Key Points



1\. `printf()` is declared in `<stdio.h>`.

2\. It displays formatted output using a format string.

3\. It can print variables, constants, and expressions.

4\. Conversion specifications determine how values are displayed.

5\. Each conversion specification must match the corresponding argument's expected type.



\## Syntax



```c

printf("format string", expression1, expression2, ...);

```



Here:



\- \*\*Format string:\*\* Contains text and conversion specifications.

\- \*\*Expressions:\*\* Provide the values to display.

\- \*\*Conversion specifications:\*\* Tell `printf()` how to format those values.



The number of arguments depends on the format string. There is no fixed small limit, but very large calls may be subject to implementation limits.



\---



\## Example Program



```c

\#include <stdio.h>



int main(void) {

&#x20;   int i = 10, j = 20;

&#x20;   float x = 43.2892f, y = 5527.0f;



&#x20;   printf("i = %d, j = %d, x = %f, y = %f\\n", i, j, x, y);



&#x20;   return 0;

}

```



\### Output



```text

i = 10, j = 20, x = 43.289200, y = 5527.000000

```



\### Explanation



1\. `i` and `j` are integer variables.

2\. `x` and `y` are floating-point variables.

3\. `%d` displays integer values.

4\. `%f` displays floating-point values.

5\. By default, `%f` displays six digits after the decimal point.

6\. `\\n` moves the output to the next line.



\---



\# 2. Conversion Specifications



Conversion specifications are special placeholders used inside the `printf()` format string.



They begin with the percentage symbol (`%`) and specify how a value should be displayed.



\### Example



```c

int age = 20;



printf("Age: %d", age);

```



\### Output



```text

Age: 20

```



Here:



\- `%d` is a conversion specification.

\- `age` contains the value `20`.

\- `printf()` displays `20` in place of `%d`.



\---



\## Anatomy of a Conversion Specification



A complete `printf()` conversion specification follows this syntax:



```text

%\[flags]\[width]\[.precision]\[length]specifier

```



\### Components



| Component | Purpose |

| :--- | :--- |

| `%` | Begins a conversion specification. |

| `flags` | Controls alignment, signs, and padding. |

| `width` | Sets the minimum field width. |

| `.precision` | Controls decimal places, digits, or string length. |

| `length` | Specifies the expected argument type or size. |

| `specifier` | Determines how the value is displayed. |



\*\*Note:\*\* Flags, width, precision, and length are optional. The conversion specifier is normally required.



\### Example



```c

printf("%+8.2f", 12.345);

```



Here:



\- `%` → Starts the conversion specification.

\- `+` → Displays a sign for positive and negative numbers.

\- `8` → Minimum field width of 8 characters.

\- `.2` → Displays two digits after the decimal point.

\- `f` → Floating-point conversion.



\### Output



```text

&#x20; +12.35

```



The result contains two leading spaces because the formatted number occupies six characters within a field of eight.



\---



\# 3. Common Conversion Specifiers



Conversion specifiers tell `printf()` what type of value to display and how to format it.



| Specifier | Expected Argument Type | Purpose |

| :--- | :--- | :--- |

| `%d` | `int` | Displays a signed decimal integer. |

| `%i` | `int` | Displays a signed decimal integer. |

| `%u` | `unsigned int` | Displays an unsigned decimal integer. |

| `%f` | `double` | Displays a floating-point number in fixed decimal notation. |

| `%e` / `%E` | `double` | Displays a number in scientific notation. |

| `%g` / `%G` | `double` | Chooses fixed or scientific notation based on the value and precision. |

| `%c` | `int` (character value) | Displays a single character. |

| `%s` | `char \*` | Displays a null-terminated string. |

| `%o` | `unsigned int` | Displays an octal (base-8) integer. |

| `%x` / `%X` | `unsigned int` | Displays a hexadecimal (base-16) integer. |

| `%p` | `void \*` | Displays a pointer value in an implementation-defined format. |

| `%%` | None | Displays a literal `%` character. |



\### Important Notes



\- In `printf()`, `%d` and `%i` both display signed decimal integers.

\- In `scanf()`, `%i` can recognize decimal, octal, and hexadecimal input based on prefixes.

\- In `printf()`, `float` arguments are automatically promoted to `double`.

\- `%f` can therefore display both `float` and `double` values.

\- Hexadecimal output uses lowercase letters with `%x` and uppercase letters with `%X`.



\---



\# 4. Length Modifiers



Length modifiers are used with conversion specifiers to indicate the expected type or size of an argument.



For example:



```c

%ld

```



Here:



\- `%` → Begins the conversion specification.

\- `l` → Length modifier for `long`.

\- `d` → Signed decimal integer conversion.



\## Common Length Modifiers



| Modifier | Meaning | Examples | Data Type |

| :--- | :--- | :--- | :--- |

| `hh` | Character-sized integer | `%hhd`, `%hhu` | `signed char`, `unsigned char` |

| `h` | Short integer | `%hd`, `%hu` | `short`, `unsigned short` |

| `l` | Long integer | `%ld`, `%lu` | `long`, `unsigned long` |

| `ll` | Long long integer | `%lld`, `%llu` | `long long`, `unsigned long long` |

| `L` | Long double | `%Lf`, `%Le` | `long double` |

| `z` | Size-related type | `%zu` | `size\_t` |



\### Example



```c

long population = 5000000L;



printf("%ld", population);

```



\### Output



```text

5000000

```



\---



\## Important: printf() vs scanf()



The conversion specifications used by `printf()` and `scanf()` are similar, but they are not always identical.



\### Floating-Point Types



| Data Type | printf() | scanf() |

| :--- | :--- | :--- |

| `float` | `%f` | `%f` |

| `double` | `%f` | `%lf` |

| `long double` | `%Lf` | `%Lf` |



\### Explanation



In `printf()`, a `float` argument is automatically promoted to `double`.



Therefore, `%f` works for both `float` and `double`.



In `scanf()`, `%f` expects a pointer to `float`, whereas `%lf` expects a pointer to `double`.



\*\*Important:\*\* Using an incorrect format specifier can cause undefined behavior.



\---



\## Printing the Result of sizeof



The `sizeof` operator returns a value of type `size\_t`.



Use `%zu` to print it.



\### Example



```c

\#include <stdio.h>



int main(void) {

&#x20;   int num = 10;



&#x20;   printf("Size: %zu bytes\\n", sizeof(num));



&#x20;   return 0;

}

```



\### Typical Output



```text

Size: 4 bytes

```



Using `%zu` makes the program portable across systems where `size\_t` may have different sizes.



\---



\# 5. Format Flags in printf()



Format flags control how values appear in the output.



They are placed immediately after the `%` symbol.



\## Common Format Flags



| Flag | Meaning | Example | Output |

| :--- | :--- | :--- | :--- |

| `-` | Left-aligns the value within the field width. | `printf("%-5d", 42);` | `42···` |

| `+` | Displays a sign for positive and negative numbers. | `printf("%+d", 42);` | `+42` |

| Space | Adds a leading space before positive signed numbers. | `printf("% d", 42);` | `·42` |

| `0` | Uses leading zeros instead of spaces when applicable. | `printf("%05d", 42);` | `00042` |

| `#` | Uses an alternative output format. | `printf("%#x", 255);` | `0xff` |



\*\*Note:\*\* The `·` symbol in the table represents a space. It is not printed by `printf()`.



\### Key Points



1\. `-` aligns the output to the left.

2\. `+` displays a positive sign when the number is non-negative.

3\. `0` adds leading zeros when padding is needed.

4\. `#` changes the formatting of certain conversions.

5\. Some flags are ignored or invalid with particular conversion specifiers.



\---



\# 6. Minimum Field Width



Field width specifies the \*\*minimum number of characters\*\* that should be used to display a value.



If the value requires fewer characters, `printf()` adds padding.



By default, padding uses spaces and the value is right-aligned.



\### Example



```c

printf("%5d", 42);

```



\### Output



```text

&#x20;  42

```



Here:



\- `5` specifies a minimum width of five characters.

\- `42` occupies two characters.

\- Three spaces are added before the number.



\### Important Points



\- Field width specifies the minimum width, not the maximum.

\- If the value requires more characters, it is printed completely.

\- The `-` flag can be used for left alignment.



\### Example



```c

printf("%-5d", 42);

```



\### Output



```text

42   

```



Here, three spaces are added after the number.



\---



\# 7. Precision in printf()



Precision controls how certain values are formatted.



It is written as a period (`.`) followed by a number.



Precision behaves differently depending on the conversion specifier.



\## Floating-Point Precision



For `%f`, precision controls the number of digits displayed after the decimal point.



\### Example



```c

printf("%.2f", 12.345);

```



\### Output



```text

12.35

```



Here, `.2` displays two digits after the decimal point.



\---



\## Integer Precision



For integer conversions such as `%d`, precision specifies the minimum number of digits.



\### Example



```c

printf("%.5d", 42);

```



\### Output



```text

00042

```



Here, `42` is padded with three leading zeros.



\---



\## String Precision



For `%s`, precision specifies the maximum number of characters to print from the string.



\### Example



```c

printf("%.4s", "Programming");

```



\### Output



```text

Prog

```



Here, only the first four characters are displayed.



\---



\## Precision Summary



| Example | Meaning |

| :--- | :--- |

| `%.2f` | Displays two digits after the decimal point. |

| `%.3d` | Displays at least three integer digits. |

| `%.4s` | Displays at most four characters from a string. |



\---



\# 8. Using printf() to Format Numbers



Field width, precision, and format flags can be combined to control numerical output.



\## Example Program



```c

\#include <stdio.h>



int main(void) {

&#x20;   int num = 42;

&#x20;   double price = 12.3456;



&#x20;   printf("Default integer: %d\\n", num);

&#x20;   printf("Field width: %5d\\n", num);

&#x20;   printf("Leading zeros: %05d\\n", num);

&#x20;   printf("Positive sign: %+d\\n", num);



&#x20;   printf("Default float: %f\\n", price);

&#x20;   printf("Two decimal places: %.2f\\n", price);

&#x20;   printf("Width and precision: %8.2f\\n", price);



&#x20;   return 0;

}

```



\### Output



```text

Default integer: 42

Field width:    42

Leading zeros: 00042

Positive sign: +42

Default float: 12.345600

Two decimal places: 12.35

Width and precision:    12.35

```



\### Explanation



1\. `%d` displays an integer.

2\. `%5d` uses a minimum width of five characters.

3\. `%05d` adds leading zeros.

4\. `%+d` displays a positive or negative sign.

5\. `%f` displays six digits after the decimal point by default.

6\. `%.2f` displays two digits after the decimal point.

7\. `%8.2f` displays two decimal places within a minimum width of eight characters.



\---



\# 9. Escape Sequences in C



Escape sequences are special character combinations used to represent characters such as newlines, tabs, and quotation marks.



They begin with a backslash (`\\`) followed by a character or a sequence of digits.



\## Key Points



\- Used to represent special characters.

\- Begin with a backslash (`\\`).

\- Commonly used in strings and character constants.

\- Help control how text appears in the output.

\- Each escape sequence represents a character value.



\---



\## Common Escape Sequences



| Escape Sequence | Meaning | Purpose |

| :--- | :--- | :--- |

| `\\n` | Newline | Moves text to the next line. |

| `\\t` | Horizontal Tab | Moves to the next horizontal tab position. |

| `\\\\` | Backslash | Represents a backslash (`\\`). |

| `\\"` | Double Quote | Represents a double quotation mark (`"`). |

| `\\'` | Single Quote | Represents a single quotation mark (`'`). |

| `\\0` | Null Character | Commonly used to terminate C strings. |

| `\\a` | Alert | Produces an alert if supported. |

| `\\b` | Backspace | Moves back one character position. |

| `\\r` | Carriage Return | Moves to the beginning of the current line. |

| `\\f` | Form Feed | Moves to a new page on supported devices. |

| `\\v` | Vertical Tab | Moves to the next vertical tab position. |

| `\\?` | Question Mark | Represents a literal question mark. |

| `\\nnn` | Octal Escape | Represents a character using one to three octal digits. |

| `\\xhh` | Hexadecimal Escape | Represents a character using one or more hexadecimal digits. |



\---



\## 1. Newline (\\n)



The newline escape sequence moves the following text to a new line.



\### Example



```c

printf("Hello\\nWorld");

```



\### Output



```text

Hello

World

```



\---



\## 2. Horizontal Tab (\\t)



The horizontal tab escape sequence moves text to the next tab position.



\### Example



```c

printf("Name\\tAge\\n");

printf("Alex\\t20\\n");

```



\### Typical Output



```text

Name    Age

Alex     20

```



The spacing may vary depending on the terminal.



\---



\## 3. Backslash (\\\\)



Used to represent a backslash character.



\### Example



```c

printf("C:\\\\Users\\\\Alex");

```



\### Output



```text

C:\\Users\\Alex

```



\---



\## 4. Double Quote (\\")



Used to display double quotation marks inside a string.



\### Example



```c

printf("He said \\"Hello\\"");

```



\### Output



```text

He said "Hello"

```



\---



\## 5. Single Quote (\\')



Used to represent a single quotation mark.



\### Example



```c

char quote = '\\'';



printf("%c", quote);

```



\### Output



```text

'

```



\---



\## 6. Null Character (\\0)



The null character is commonly used to mark the end of a C string.



It has a numeric value of zero and is not a visible character.



\### Example



```c

char name\[] = {'A', 'l', 'e', 'x',  '\\0'};



printf("%s", name);

```



\### Output



```text

Alex

```



\### Explanation



1\. The array contains the characters `A`, `l`, `e` and `x`.

2\. `\\0` marks the end of the string.

3\. `%s` prints characters until the null terminator is reached.



\---



\# 10. Numeric Escape Sequences



C also supports escape sequences that represent character values using octal and hexadecimal numbers.



\## Octal Escape



An octal escape begins with a backslash followed by one to three octal digits (`0` to `7`).



\### Example



```c

printf("\\101");

```



\### Output



```text

A

```



Here, octal `101` represents the character `A` in ASCII.



\---



\## Hexadecimal Escape



A hexadecimal escape begins with `\\x`, followed by one or more hexadecimal digits.



\### Example



```c

printf("\\x41");

```



\### Output



```text

A

```



Here, hexadecimal `41` represents the character `A` in ASCII.



\### Important Note



Unlike octal escapes, hexadecimal escapes do not stop after a fixed number of digits.



They continue until a character that is not a hexadecimal digit is encountered.



\---



\# 11. Complete Escape Sequence Example



```c

\#include <stdio.h>



int main(void) {



&#x20;   printf("Hello\\nWorld\\n");

&#x20;   printf("Name:\\tAlex\\n");

&#x20;   printf("Path: C:\\\\Users\\\\Alex\\n");

&#x20;   printf("Message: \\"Welcome to C\\"\\n");



&#x20;   return 0;

}

```



\### Output



```text

Hello

World

Name:   Alex

Path: C:\\Users\\Alex

Message: "Welcome to C"

```



\---



\# 12. Good Practices for Formatted Output



These practices help make C programs more reliable, readable, and portable.



\## 1. Match Format Specifiers with Data Types



Always use the correct conversion specifier for the argument being printed.



\### Example



```c

int age = 20;

double price = 12.50;



printf("%d\\n", age);

printf("%.2f\\n", price);

```



Incorrect format specifiers can cause unexpected output or undefined behavior.



\---



\## 2. Use Compiler Warnings



Compiler warnings can help identify mistakes in format strings and argument types.



For GCC or Clang, useful options include:



```bash

gcc -std=c11 -Wall -Wextra -Wformat program.c -o program

```



These options help identify common problems without making the source code more complicated.



\---



\## 3. Understand the Return Value of printf()



The `printf()` function returns the number of characters written if successful.



If an output error occurs, it returns a negative value.



\### Example



```c

\#include <stdio.h>



int main(void) {

&#x20;   int count;



&#x20;   count = printf("Hello");



&#x20;   printf("\\nCharacters printed: %d\\n", count);



&#x20;   return 0;

}

```



\### Output



```text

Hello

Characters printed: 5

```



\### Explanation



\- `printf("Hello")` prints five characters.

\- The return value `5` is stored in `count`.

\- The second `printf()` displays that value.



\---



\# Quick Summary



| Concept | Purpose |

| :--- | :--- |

| `printf()` | Displays formatted output. |

| Format String | Contains ordinary text and conversion specifications. |

| Conversion Specifier | Determines how an argument is displayed. |

| Length Modifier | Specifies the expected argument type or size. |

| Format Flags | Control signs, padding, and alignment. |

| Field Width | Specifies the minimum output width. |

| Precision | Controls decimal places, digits, or string length. |

| Escape Sequences | Represent special characters. |

| `%zu` | Used to print values of type `size\_t`. |

| `printf()` Return Value | Reports the number of characters written or an output error. |



\---



\## Key Takeaway



Formatted output allows programmers to control how values are displayed.



\- \*\*Conversion specifications\*\* determine how values are interpreted and printed.

\- \*\*Format flags\*\* control alignment, signs, and padding.

\- \*\*Field width\*\* controls the minimum space used.

\- \*\*Precision\*\* controls how much of a value is displayed.

\- \*\*Escape sequences\*\* represent special characters and control text formatting.



Understanding these concepts helps programmers produce clear, readable, and properly formatted output in C.



