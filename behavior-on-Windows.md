The behavior you're seeing depends on the platform's implementation of `printf`. Here's what happens:

1. **Windows (`|%.03s|` producing `|(nu|`)**: It seems that on Windows, `printf` treats `NULL` as the string `"(null)"` and truncates it to the first 3 characters, hence the output `|(nu|`.

2. **WSL (`|%.03s|` producing `||`)**: On Linux (and WSL being a Linux environment), `printf` tends to treat `NULL` differently—usually printing nothing when `NULL` is passed as a string pointer, so you're seeing an empty string `""` as the output.

The C standard does not strictly specify how `NULL` should be handled in `printf` with `%s`, so variations between implementations are normal. Many platforms print `(null)` when encountering a `NULL` pointer, but they handle string precision (like `%.03s`) differently.

For consistency across platforms, you might want to handle `NULL` explicitly in your `ft_printf` replica by checking if the string pointer is `NULL` and substituting `(null)` or some other default behavior manually.