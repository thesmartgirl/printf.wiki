When dealing with pointers and their values in C, choosing between `uintptr_t` and `void *` depends on your needs:

### 1. **`void *`**:
   - **Purpose**: A `void *` is a generic pointer type that can point to any data type. It is used when you want to store or manipulate an actual pointer, without caring about the specific type it points to.
   - **Best Use Case**: Use `void *` when you are working with memory addresses as pointers to data (e.g., passing around pointers to functions or manipulating data structures).
   - **Example**:
     ```c
     void *ptr = malloc(sizeof(int));
     ```
   - **Advantage**: It's semantically correct when you are working with real pointers and when type safety matters. Functions like `malloc` return `void *`, and you can cast it to any pointer type.

### 2. **`uintptr_t`**:
   - **Purpose**: `uintptr_t` is an integer type guaranteed to be able to store a pointer. It is defined in `<stdint.h>`. It's useful when you need to store or manipulate the numeric value of a pointer (the memory address) as an integer rather than as a true pointer.
   - **Best Use Case**: Use `uintptr_t` when you are working with the pointer value as an integer, such as for arithmetic, bitwise operations, or storing pointer values in places where integers are expected.
   - **Example**:
     ```c
     uintptr_t address = (uintptr_t)ptr;
     ```
   - **Advantage**: It allows for safe pointer arithmetic or when you need to convert between pointer types and integer types without loss of information.

### Which is Better?

- **If you are working with actual pointers**, such as passing memory addresses around or dereferencing them, then `void *` is the better choice. It provides clarity and ensures that the pointer's semantic meaning is preserved.
  
- **If you need to perform pointer arithmetic, store a pointer as a numeric value, or cast between pointers and integers**, then `uintptr_t` is preferable. It gives you an explicit way to treat the pointer as a raw address.

### In Context of `%p` (Pointer Printing):
For printing a pointer in formats like `%p`, using `void *` is generally better because:
- `%p` expects a `void *`.
- It's clear you're dealing with a pointer, and it aligns with how C expects pointer types.

In contrast, `uintptr_t` is useful for internal representation but not necessary for standard pointer usage like printing with `%p`.