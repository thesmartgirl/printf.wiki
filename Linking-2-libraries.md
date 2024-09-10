When you compile `libftprintf.a`, it needs to include all the necessary functions from `libft.a` to work correctly. However, during the final linking stage, the linker needs to resolve all the symbols used in the code. Here’s a breakdown of why you need to link both libraries:

### 1. **Static Libraries and Linking**

When you link with `libftprintf.a`, it includes only the object files that are part of `libftprintf.a`. If `libftprintf.a` uses functions from `libft.a`, those functions must also be available during the final linking stage. The `libftprintf.a` library might reference functions from `libft.a`, but if `libft.a` is not explicitly linked, the linker won’t be able to resolve those references.

### 2. **Symbol Resolution**

During the final linking phase, the linker resolves symbols to their definitions. If you use functions from `libft.a` in `libftprintf.a`, the linker needs to find those functions in the linked libraries. By including both `-lftprintf` and `-lft`, you ensure that:

- `-lftprintf` provides the implementations of the functions in `libftprintf`.
- `-lft` provides the implementations of the functions from `libft` that `libftprintf` relies on.

### 3. **Library Dependencies**

Even though `libftprintf.a` includes object files from `libft.a`, the linker does not automatically know that `libftprintf.a` depends on `libft.a` unless you explicitly link both. Think of it as a dependency that needs to be fulfilled. When linking, you are essentially telling the linker to include all necessary object files from all specified libraries.

### 4. **Order of Linking**

The order in which libraries are specified can affect linking. Libraries are searched in the order they are provided. If `libftprintf.a` references functions from `libft.a`, `libft.a` should appear after `libftprintf.a` in the link command. This ensures that when the linker encounters unresolved symbols in `libftprintf.a`, it will find them in `libft.a`.

### Example Command:

```bash
cc -Wall -Wextra -Werror main.c -L. -lftprintf -L../libft -lft -o program_name
```

Here’s how this works:
- `-L.` specifies the current directory for `libftprintf.a`.
- `-lftprintf` links with `libftprintf.a`.
- `-L../libft` specifies the directory containing `libft.a`.
- `-lft` links with `libft.a`.

### Summary

In summary, even though `libftprintf.a` includes `libft.a`, the linker still needs to explicitly link `libft.a` to resolve all symbols used in `libftprintf.a`. This ensures that all references are correctly resolved during the final linking stage.