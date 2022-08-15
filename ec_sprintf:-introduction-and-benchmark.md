# Function: ec_sprintf
<img src="https://img.shields.io/badge/Header-%3Cec%2Fio.h%3E-blueviolet" height="30" /><br />
<img src="https://img.shields.io/badge/Syntax-int%20ec__sprintf%28%20char%20%2A%20str%2C%20const%20char%20%2A%20format%2C%20...%20%29%3B-26A269" height="30" /><br />
<img src="https://img.shields.io/badge/Brief%E3%85%A4-Write%20formatted%20data%20to%20string.-5E5086" height="30" /><br />

Writes the string pointed by format into the given string. If format includes format specifiers (sub-sequences beginning with `%`), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers.

The size of the buffer should be large enough to contain the entire resulting string.

A terminating null character is automatically appended after the content.

The main difference between ec_sprintf and the standard sprintf is the addition of new formats and the possibility of adding new formats on all platforms and all compilers, not just GNU GCC compiler.

To use eclibc additional formats, the format should be a sub-sequence beginning with `%!`

To see a comprehensive list of formats with examples, please check [ec_printf](https://github.com/ExoticCandyC/eclibc/wiki/ec_sprintf:-introduction-and-benchmark) wiki page.

# ⚙️ Parameters
<img src="https://img.shields.io/badge/Parameter-char%20%2A%20str-97328C" height="30" /><br />

Pointer to a character array where the resulting string is stored. The array should be large enough to contain the resulting string.

<img src="https://img.shields.io/badge/Parameter-const%20char%20%2A%20format-97328C" height="30" /><br />

A string that contains the text to be written to the standard output.<br />
It can optionally contain embedded format specifiers that are replaced by the values specified in subsequent additional arguments and formatted as requested.<br />

A format specifier follows the standard sprintf's prototype:<br />
<p align="center">
<img src="https://img.shields.io/badge/%25%5Bflags%5D%5Bwidth%5D%5B.precision%5D%5Blength%5Dspecifier-198A7A" height="30" />
</p>

To use additional formats introduced in eclibc, you should follow this prototype:<br />
<p align="center">
<img src="https://img.shields.io/badge/%25%21%5B%5Ealt%20mode%5D%5Bformats%5Dspecifier-198A7A" height="30" />
</p>

The only specifier in this function that doesn't act like the way it does in sprintf is printing a double value in it's scientific form. It will be added in future releases.

To see a comprehensive list of formats with examples, please check [ec_printf](https://github.com/ExoticCandyC/eclibc/wiki/ec_sprintf:-introduction-and-benchmark) wiki page.

# ↩️ Return Value
The total number of characters written is returned. This count does not include the additional null-character automatically appended at the end of the string.

# 💡 Example

```c
/* ec_sprintf example */
#include <ec/string.h>
#include <ec/io.h>

int main ()
{
  char buffer [50];
  int n, a=5, b=3;
  n = ec_sprintf (buffer, "%d plus %d is %d", a, b, a+b);
  ec_printf ("[%s] is a string %d chars long\n",buffer,n);
  return 0;
}
```

Output:
```
[5 plus 3 is 8] is a string 13 chars long
```

# ⏱️ Benchmark
The function "ec_performance_compare" from <ec/benchmark/compare.h> has been used to compare the performance of "ec_printf" against the standard "printf" function. The test is comprised of 4 parts.<br />
1. Constant string printing: The compiler removes the printf call and directly prints the constant string on the chosen buffer.<br />
2. Floating point printing: Printing floating points and floating point calculations in general are one of the slowest tasks.<br />
3. Complex format printing: Mixing different specifier formats to get the average performance.<br />
4. All three tests at the same time together.

(Center is NOT 0)

<p align="center"><img src="https://raw.githubusercontent.com/ExoticCandyC/media/main/sprintf_bench.webp" /></p>

## 📄 Comparison log output

### Constant strings - no formatting

Even though glibc `sprintf` has the courtesy of getting replaced by `strcpy` during the compile time, eclibc `ec_sprintf` does the optimization using pre-processor macros, to a point that it performs slightly faster than glibc `sprintf` since it will replace the calls inline and produces less assembly instructions. (but the time difference is totally negligible) 

To get the most accurate results, one billion iterations has been used.

```c
char temp[1024];
   sprintf(temp, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_sprintf(temp, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
```

```
Comparison test results:
    Iterations: 1,000,000,000
        "glibc_sprintf" statistics:
            Start:     Mon Aug 15 17:03:20 2022
            Finish:    Mon Aug 15 17:03:25 2022
            Elapsed:   4,566,262[us]
        "eclibc_ec_sprintf" statistics:
            Start:     Mon Aug 15 17:03:25 2022
            Finish:    Mon Aug 15 17:03:29 2022
            Elapsed:   4,552,872[us]

Benchmark graph:
    Speed percentile - higher is better:
        glibc_sprintf        >  99.70% [################ ]
        eclibc_ec_sprintf    > 100.00% [#################]

```

### Floating Point formatting 

Using highly optimized algorithms, `ec_sprintf` performs more than 3x faster when it comes to floating point formatting.

```c
char temp[1024];
   sprintf(temp, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
ec_sprintf(temp, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
```

```
Comparison test results:
    Iterations: 100,000,000
        "glibc_sprintf" statistics:
            Start:     Mon Aug 15 17:27:50 2022
            Finish:    Mon Aug 15 17:29:00 2022
            Elapsed:   70,272,716[us]
        "eclibc_ec_sprintf" statistics:
            Start:     Mon Aug 15 17:29:00 2022
            Finish:    Mon Aug 15 17:29:23 2022
            Elapsed:   22,452,131[us]

Benchmark graph:
    Speed percentile - higher is better:
        glibc_sprintf        >  31.94% [######           ]
        eclibc_ec_sprintf    > 100.00% [#################]
```

### Complex formatting

As you can see, on an average formatting task, `ec_sprintf` performs 25-30% faster than `sprintf`.

```c
char temp[1024];
   sprintf(temp, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
ec_sprintf(temp, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
    Iterations: 100,000,000
        "glibc_sprintf" statistics:
            Start:     Mon Aug 15 17:18:07 2022
            Finish:    Mon Aug 15 17:19:06 2022
            Elapsed:   58,696,533[us]
        "eclibc_ec_sprintf" statistics:
            Start:     Mon Aug 15 17:19:06 2022
            Finish:    Mon Aug 15 17:19:50 2022
            Elapsed:   43,971,857[us]

Benchmark graph:
    Speed percentile - higher is better:
        glibc_sprintf        >  74.91% [############     ]
        eclibc_ec_sprintf    > 100.00% [#################]
```

### All three tests at the same time

This test is a good way to do the comparison on an average basis. As the results show, on an average basis, `ec_sprintf` is nearly 2x faster than `sprintf`.

```c
char temp[1024];
   sprintf(temp, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
   sprintf(temp, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
   sprintf(temp, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);

ec_sprintf(temp, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_sprintf(temp, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
ec_sprintf(temp, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
    Iterations: 100,000,000
        "glibc_sprintf" statistics:
            Start:     Mon Aug 15 17:21:40 2022
            Finish:    Mon Aug 15 17:23:51 2022
            Elapsed:   131,497,064[us]
        "eclibc_ec_sprintf" statistics:
            Start:     Mon Aug 15 17:23:51 2022
            Finish:    Mon Aug 15 17:24:59 2022
            Elapsed:   67,335,132[us]

Benchmark graph:
    Speed percentile - higher is better:
        glibc_sprintf        >  51.20% [#########        ]
        eclibc_ec_sprintf    > 100.00% [#################]
```
