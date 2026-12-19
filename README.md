# ft_printf

A custom C implementation of the `printf`-style formatted output function.

## Supported conversions

The formatter dispatches the following conversion specifiers:

| Specifier | Output |
|---|---|
| `%c` | Character |
| `%s` | String |
| `%p` | Pointer address |
| `%d`, `%i` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%x`, `%X` | Lowercase or uppercase hexadecimal |
| `%%` | Literal percent sign |

The implementation is split into conversion-specific helpers, with the public declaration in `ft_printf.h`.

## Build

Requirements: a C compiler and GNU Make.

```bash
make
```

This creates the static library `libftprintf.a`.

Available maintenance targets:

```bash
make clean
make fclean
make re
```

## Integration

Include `ft_printf.h` and link the generated archive:

```bash
cc -Wall -Wextra -Werror -I. main.c libftprintf.a -o app
```

## Implementation notes

The project focuses on variadic arguments (`va_list`), conversion dispatch, integer formatting, pointer formatting, and counting the number of characters written.

This is an educational implementation. It should not be assumed to support every feature or edge case of the platform's standard `printf`; consult the source for the exact behaviour.
