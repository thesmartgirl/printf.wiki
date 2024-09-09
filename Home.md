Welcome to the printf wiki!

You can find documentation for how `printf` and other variadic functions behave, including the lack of type-checking and argument promotion, in a few key places:

### 1. **The C Standard (ISO/IEC 9899)**
   - The behavior of `printf` is defined in the C Standard. The sections relevant to `printf` are in **Section 7.21** ("Input/Output") of the C11 or C99 standard (depending on which version you're using).
   - Specifically, the `printf` function's behavior is detailed in **7.21.6.1** ("The fprintf function") of the C Standard, and its variadic argument handling is covered under **7.16** (for variadic functions in general).

### 2. **C Standard Library Documentation (e.g., glibc, POSIX)**
   - **GNU C Library Documentation** (glibc) provides detailed explanations of `printf` and its format specifiers. It explains what the `%d` format specifier expects, how arguments are promoted, and what happens in the event of mismatches:
     - [GNU libc printf documentation](https://www.gnu.org/software/libc/manual/html_node/Formatted-Output-Functions.html)
   
   - **POSIX Documentation** also covers the standard behavior of `printf` in Unix-like systems. It's useful if you're working in a POSIX-compliant environment:
     - [POSIX printf documentation](https://pubs.opengroup.org/onlinepubs/9699919799/functions/printf.html)

### 3. **Compiler Documentation (e.g., GCC, Clang)**
   - Some compilers have built-in warnings to catch format specifier mismatches at compile time. GCC and Clang, for instance, provide documentation on the `-Wformat` flag, which checks for mismatches between format specifiers and argument types:
     - [GCC -Wformat documentation](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html#Warning-Options)
   
   This documentation explains how the compiler tries to detect mismatches between format specifiers and arguments for functions like `printf`.

### 4. **C Programming References & Books**
   - Books like **"The C Programming Language"** by Kernighan and Ritchie (K&R) explain how `printf` works in detail. Chapter 7 of the book discusses formatted input and output, including the specifics of `printf`.

### 5. **man pages on Unix/Linux systems**
   - You can also consult the **`man` pages** for `printf` on Unix/Linux systems:
     - In your terminal, type `man 3 printf` to get detailed information on the function's behavior and format specifiers.
  
Each of these sources will provide detailed information on how variadic functions like `printf` behave, including the lack of type-checking and the promotion of arguments.
