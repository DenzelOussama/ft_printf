*This project has been created as part of the 42 curriculum by olgarh.*

# ft_printf

## Description

`ft_printf` is a custom implementation of the standard C `printf` function. The project focuses on parsing a format string and handling the different format specifiers to produce formatted output, using variadic functions to accept a variable number of arguments.

It returns the number of characters printed, or `-1` if an error occurs.

### Supported conversions

| Specifier | Argument type  | Output                                   |
|-----------|----------------|------------------------------------------|
| `%c`      | `char`         | a single character                       |
| `%s`      | `char *`       | a string                                 |
| `%d`, `%i`| `int`          | a signed decimal integer                 |
| `%u`      | `unsigned int` | an unsigned decimal integer              |
| `%x`      | `unsigned int` | an unsigned hexadecimal (lowercase)      |
| `%X`      | `unsigned int` | an unsigned hexadecimal (uppercase)      |
| `%p`      | `void *`       | the address of a pointer, in hexadecimal |
| `%%`      | none           | a literal `%` character                  |

### Project structure

- `ft_printf.c`: the main file, containing `ft_printf` and the function that dispatches each specifier
- `ft_executing.c`: the functions that print each type (character, string, number, hexadecimal, pointer)
- `ft_printf.h`: the header file, holding all the prototypes
- `ft_strlen.c`: a custom `strlen` function
- `Makefile`: the build configuration
- `README.md`: this file, describing the project

## Algorithm and data structures

### Algorithm

1. `ft_printf` reads the format string once, character by character. A `va_list` goes through the extra arguments (`va_start` at the beginning, `va_end` at the end).
2. A normal character is written with `write` and counted.
3. On a `%`, the next character selects the conversion. The matching argument is read with `va_arg` using the right type, and the matching print function is called.
4. Numbers are printed recursively: the function first prints the number divided by the base, then the last digit. This puts the digits in the right order without a buffer.
   - `%d`, `%i`: the number is stored in a `long`, so `INT_MIN` can be negated safely.
   - `%u`, `%x`, `%X`: the base is given by a string of digits (`"0123456789"`, `"0123456789abcdef"` or `"0123456789ABCDEF"`).
   - `%p`: the address is read as a `void *` and stored in an `size_t`. A `NULL` pointer prints `(nil)`.
   - `%s`: a `NULL` string prints `(null)`.
5. Every `write` is checked. If one fails, the function stops and returns `-1`. Otherwise it returns the number of characters printed.

### Data structures

- `va_list`: goes through the variadic arguments.
- `int *count`: one counter shared by all the print functions. It holds the number of characters written, or `-1` on error.
- Digit strings: used as lookup tables. The value of a digit is its index in the string.

There are no dynamic allocations, no global variables and no custom structures.

## Instructions

### Compilation

Run `make` in the project folder. It builds the static library `libftprintf.a`.

Other rules:

- `make clean`: removes the object files
- `make fclean`: removes the object files and `libftprintf.a`
- `make re`: rebuilds everything from scratch

### Usage

The prototype of the function is:

```c
int	ft_printf(const char *format, ...);
```

Include `ft_printf.h` in your own file, for example `main.c`:

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("Hello %s! %d in hex is %x\n", "world", 255, 255);
	return (0);
}
```

Then compile it with the library and run it:

```
cc main.c libftprintf.a
./a.out
```

## Resources

- [Variadic functions in C (GeeksforGeeks)](https://www.geeksforgeeks.org/c/variadic-functions-in-c/)
- [printf (MaiZure's Projects)](https://www.maizure.org/projects/printf/)

### AI usage

AI was used for the following tasks:

- finding resources
- explaining complex low-level topics and the theory behind them
- helping me in writing this README
