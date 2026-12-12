# C Programming

[Visit GeeksForGeeks](https://www.geeksforgeeks.org/c/c-language-introduction/)

1. C is a general-purpose programming language developed by `Dennis Ritchie` at Bell Labs in the early `1970s`.
2. It provides `low-level memory access` and efficient execution, making it suitable for system and application programming.

## Structure of a C Program

### 1. Header Files

```c
#include <stdio.h>
```

This includes standard input/output functions such as `printf()` and `scanf()`. Other common headers include `string.h`, `math.h`, and `stdlib.h`.

### 2. Main Function

```c
int main()
```

This is the entry point of a C program. Program execution starts from this function and returns an integer value using `return 0;`.

### 3. Comments

`//` is used for single-line comments and `/* ... */` for multi-line comments. Comments are ignored by the compiler and are used for documentation.

### 4. Statements

Statements contain executable instructions. For example:

```c
printf("Hello, World!");
```

This displays the text `"Hello, World!"` on the screen.

### 5. Return Statements

```c
return 0;
```

This terminates the `main()` function, and the value `0` indicates successful execution of the program.

[C Program Execution](https://www.mycplus.com/wp-content/uploads/2018/01/c-hello-world-program-anatomy-explained-1024x576.webp)

---

## Hello World Program in C

This simple program demonstrates the basic structure of a C program. Example: `hello.c`

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

This outputs `"Hello, World!"` to the screen when compiled.

---

## Compilation Process of C Programs

### 1. Create a C Source File

We already have `hello.c` with the Hello World program in it.

### 2. Compile the Program Using GCC

Open the terminal in the directory where `hello.c` is located.

Execute:

```bash
gcc hello.c -o hello
```

Here:

- `gcc` invokes the GCC compiler driver.
- `hello.c` is the source code file.
- `hello` is the generated executable.
- `-o` specifies the output executable name.

### 3. Execute the Program

Run the generated executable:

```bash
./hello
```

The program will execute, and the output will be shown in the terminal.

[Output](https://media.geeksforgeeks.org/wp-content/uploads/20230406112620/c-source-file-compliled-and-executed.webp)

---

## Stages of the C Compilation Process

C program compilation consists of four stages that convert human-readable C code into a machine-native executable.

[Compilation Process](https://media.geeksforgeeks.org/wp-content/uploads/20261202103518882343/Compilation-Process-in-C.png)

### 1. Preprocessing

It is the first stage of the compilation process, in which the preprocessor handles directives beginning with `#` before the compiler processes the C code.

The main tasks performed in this stage are:

1. Include the contents of header files in the program.
2. Expand *macros* and process conditional compilation directives.
3. Remove *comments* during preprocessing.

For example, if the source file contains:

```c
#define VALUE 10
int num = VALUE;
```

The preprocessor expands the macro to:

```c
int num = 10;
```

To generate the preprocessed file:

```bash
gcc -E filename.c -o filename.i
```

---

### 2. Compilation

The compiler translates C code into assembly code for the target architecture.

During compilation, the compiler performs the following operations:

1. Checks syntax and language constraints.
2. Performs semantic analysis and type checking.
3. Applies optimizations according to compiler settings.
4. Generates assembly instructions.

To generate assembly instructions:

#### Using GCC

```bash
gcc -S hello.i -o hello.s
```

#### Using `objdump`

```bash
objdump -d hello
```

[Assembly File](https://media.geeksforgeeks.org/wp-content/uploads/20230406112833/c-compilation-assembly-code.webp)

---

### 3. Assembly

The assembler converts assembly instructions into machine code and generates an object file.

An object file contains:

1. Machine instructions for the target processor.
2. Symbol information for functions and variables.
3. Relocation information required during linking.

To generate the object file:

```bash
gcc -c hello.s -o hello.o
```

[Object File](https://media.geeksforgeeks.org/wp-content/uploads/20230406112945/c-compilation-binary-file_1.webp)

---

### 4. Linking

Linking combines object files and required libraries to produce the final executable program.

The linker performs the following operations:

1. Combines compiled code with runtime startup code.
2. Connects functions or variables from one source file to rogram calls `printf()`, the linker resolves the reference to its implementation in the C standard library (`libc`). With dynamic linking, the library implementation is loaded at runtime.

The resulting file is an executable program on Linux.

https://media.geeksforgeeks.org/wp-content/uploads/20261202105001658156/frame_23.webp

---

## Files Generated During Compilation

| File | Description |
|--------|-------------|
| `hello.c` | Original C source file |
| `hello.i` | Preprocessed C source code |
| `hello.s` | Assembly code |
| `hello.o` | Object file containing machine code and linking information |
| `hello` | Final executable program |

---

## Common Errors During Compilation

Errors can occur at different stages of the compilation process.

| Stage | Common Errors |
|---------|--------------|
| **Preprocessing** | Missing header files and invalid preprocessor directives |
| **Compilation** | Syntax errors, undeclared identifiers, and type-related constraint violations |
| **Assembly** | Invalid or unsupported assembly instructions |
| **Linking** | Undefined references, multiple symbol definitions, and missing libraries |