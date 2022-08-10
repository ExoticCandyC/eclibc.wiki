# Function: ec_printf
<img src="https://img.shields.io/badge/Header-%3Cec%2Fio.h%3E-blueviolet" height="30" /><br />
<img src="https://img.shields.io/badge/Syntax-void%20ec__printf%28const%20char%20%2A%20format%2C%20...%29%3B-26A269" height="30" /><br />
<img src="https://img.shields.io/badge/Brief%E3%85%A4-Print%20formatted%20data%20to%20the%20standard%20output.-5E5086" height="30" /><br />

Writes the string pointed by format to the standard output. If format includes format specifiers (sub-sequences beginning with `%`), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers.

The main difference between ec_printf and the standard printf is the addition of new formats and the possibility of adding new formats on all platforms and all compilers, not just GNU GCC compiler.

To use eclibc additional formats, the format should be a sub-sequence beginning with `%!`

# ⚠️ Warning
This function is not thread safe, and if it is supposed to be used in multiple threads, one should either use the thread safe version of this function,  
[ec_printf_safe](https://github.com/ExoticCandyC/eclibc/wiki/ec_printf_safe:-introduction-and-benchmark), or use a mutex to make sure this function is not invoked multiple times simultaneously. The difference between these two function is this one uses global variables to perform less assembly instructions during the printing process and hence, gain more speed. The thread safe version uses local variables, so, it is totally safe to call multiple instances of that function at the same time. 

But on average, the thread safe function [ec_printf_safe](https://github.com/ExoticCandyC/eclibc/wiki/ec_printf_safe:-introduction-and-benchmark) is 5-15% slower than [ec_printf](https://github.com/ExoticCandyC/eclibc/wiki/ec_printf:-introduction-and-benchmark). You can see the comparison [here](https://github.com/ExoticCandyC/eclibc/wiki/ec_printf_safe:-introduction-and-benchmark).

# ⚙️ Parameters
<img src="https://img.shields.io/badge/Parameter-const%20char%20%2A%20format-97328C" height="30" /><br />

A string that contains the text to be written to the standard output.<br />
It can optionally contain embedded format specifiers that are replaced by the values specified in subsequent additional arguments and formatted as requested.<br />

A format specifier follows the standard printf's prototype:<br />
<p align="center">
<img src="https://img.shields.io/badge/%25%5Bflags%5D%5Bwidth%5D%5B.precision%5D%5Blength%5Dspecifier-198A7A" height="30" />
</p>

To use additional formats introduced in eclibc, you should follow this prototype:<br />
<p align="center">
<img src="https://img.shields.io/badge/%25%21%5B%5Ealt%20mode%5D%5Bformats%5Dspecifier-198A7A" height="30" />
</p>

The only specifier in this function that doesn't act like the way it does in printf is printing a double value in it's scientific form. It will be added in future releases.

## 📙 Standard C specifiers
<table align="center">
  <tr>
    <th>Specifier</th>
    <th>Output</th>
  </tr>
  <tr>
    <th> d or i </th>
    <th align="left">Signed decimal integer </th>
  </tr>
  <tr>
    <th> u </th>
    <th align="left">Unsigned decimal integer </th>
  </tr>
  <tr>
    <th> o </th>
    <th align="left">Unsigned octal integer </th>
  </tr>
  <tr>
    <th> X </th>
    <th align="left">Unsigned hexadecimal integer in upper-case form </th>
  </tr>
  <tr>
    <th> x </th>
    <th align="left">Unsigned hexadecimal integer in lower-case form </th>
  </tr>
  <tr>
    <th> E or e </th>
    <th align="left">Scientific notation, since it is not implemented, it prints the double value </th>
  </tr>
  <tr>
    <th> F or f </th>
    <th align="left">Decimal floating point </th>
  </tr>
  <tr>
    <th> G or g </th>
    <th align="left">should use the shortest form, but for now, just prints the double value </th>
  </tr>
  <tr>
    <th> c </th>
    <th align="left">Character </th>
  </tr>
  <tr>
    <th> S or s </th>
    <th align="left">String of characters </th>
  </tr>
  <tr>
    <th> p </th>
    <th align="left">Address of a pointer </th>
  </tr>
  <tr>
    <th> t </th>
    <th align="left">Pointer difference (64 bit unsigned integer)</th>
  </tr>
  <tr>
    <th> Z or z </th>
    <th align="left">size_t value (unsigned integer)</th>
  </tr>
</table>

## 📏 Modified length specifiers
<table align="center">
  <tr>
    <th></th>
    <th colspan="4">Output</th>
  </tr>
  <tr>
    <th>Length:</th>
    <th>h</th>
    <th>(none)</th>
    <th>l</th>
    <th>ll or L or q</th>
  </tr>
  <tr>
    <th> Signed integer </th>
    <th> 8 bit value <br /> -128 to 127 </th>
    <th> 16 bit value <br /> −32,768 to 32,767 </th>
    <th> 32 bit value <br /> -2,147,483,648 <br /> to <br /> 2,147,483,647 </th>
    <th> 64 bit value <br /> -9,223,372,036,854,775,808 <br /> to <br /> 9,223,372,036,854,775,807 </th>
  </tr>
  <tr>
    <th> Unsigned integer </th>
    <th> 8 bit value <br /> 0 to 255 </th>
    <th> 16 bit value <br /> 0 to 65,535 </th>
    <th> 32 bit value <br /> 0 to 4,294,967,295 </th>
    <th> 64 bit value <br /> 0 to 18,446,744,073,709,551,615 </th>
  </tr>
  <tr>
    <th> Double </th>
    <th colspan="4"> 64 bit value <br /> -2,147,483,648 to 2,147,483,647 </th>
  </tr>
  <tr>
    <th> size_t </th>
    <th colspan="4"> 64 bit value <br /> 0 to 18,446,744,073,709,551,615 </th>
  </tr>
  <tr>
    <th> character </th>
    <th colspan="4"> Only 8 bit characters are supported by the standard printf function </th>
  </tr>
</table>

## 📗 ECC eclibc specifiers
<table align="center">
  <tr>
    <th>Specifier</th>
    <th>Input</th>
    <th>Output</th>
    <th>Example</th>
  </tr>
  <tr>
    <th colspan="4">Time format specifiers</th>
  </tr>
  <tr>
    <th> t </th>
    <th align="left"> time_seconds_t (uint32_t) </th>
    <th align="left">Time of day</th>
    <th>14:23:36</th>
  </tr>
  <tr>
    <th> T </th>
    <th align="left"> Standard c "struct tm" </th>
    <th align="left">Time of day</th>
    <th>06:25:57</th>
  </tr>
  <tr>
    <th> s </th>
    <th align="left"> time_seconds_t (uint32_t) </th>
    <th align="left">Time of day, omitting the seconds</th>
    <th>15:48</th>
  </tr>
  <tr>
    <th> S </th>
    <th align="left"> Standard c "struct tm" </th>
    <th align="left">Time of day, omitting the seconds</th>
    <th>08:04</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">In alternative mode, hour is printed in 12 hour mode</th>
    <th>02:57:36 PM</th>
  </tr>
  <tr>
    <th colspan="4">Date format specifiers</th>
  </tr>
  <tr>
    <th> d </th>
    <th align="left"> Standard c "struct tm" </th>
    <th align="left">Date, using 2 digits for year</th>
    <th>10/07/22</th>
  </tr>
  <tr>
    <th> D </th>
    <th align="left"> Standard c "struct tm" </th>
    <th align="left">Date, using 4 digits for year</th>
    <th>10/07/2022</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">In alternative mode, US date format is used</th>
    <th>August 10th, 2022</th>
  </tr>
  <tr>
    <th colspan="4">ASN.1 format</th>
  </tr>
  <tr>
    <th>Z</th>
    <th align="left"> Standard c "struct tm" </th>
    <th align="left">ASN.1 date-time format</th>
    <th>2022-07-10T15:05:51Z</th>
  </tr>
  <tr>
    <th colspan="4">General data types</th>
  </tr>
  <tr>
    <th> b </th>
    <th align="left"> Unsigned Integer </th>
    <th align="left">Shows the binary form of the number</th>
    <th>10110101</th>
  </tr>
  <tr>
    <th> o </th>
    <th align="left"> Unsigned Integer </th>
    <th align="left">Shows the octal form of the number</th>
    <th>265</th>
  </tr>
  <tr>
    <th> h </th>
    <th align="left"> Unsigned Integer </th>
    <th align="left">Shows the hex form of the number</th>
    <th>b5</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">In alternative mode, capital letters are used</th>
    <th>B5</th>
  </tr>
  <tr>
    <th> B </th>
    <th align="left"> Boolean / unsigned int </th>
    <th align="left">Prints the textual form of the boolean</th>
    <th>False</th>
  </tr>
  <tr>
    <th> U </th>
    <th align="left"> UTF-8 character </th>
    <th align="left">Prints the given UTF8 character</th>
    <th>🍬 (0x1F36C)</th>
  </tr>
  <tr>
    <th colspan="4">Network Formats</th>
  </tr>
  <tr>
    <th> P </th>
    <th align="left"> ec_phonenumber_t (uint64_t) </th>
    <th align="left">Prints the given phone number</th>
    <th>+123456789012</th>
  </tr>
  <tr>
    <th> i </th>
    <th align="left"> ec_ipv4_t </th>
    <th align="left">Prints the given IPv4 address</th>
    <th>192.168.1.1</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="3">Accepts a 32bit unsigned integer instead of ec_ipv4_t</th>
  </tr>
  <tr>
    <th> I </th>
    <th align="left"> ec_ipv6_t </th>
    <th align="left">Prints the given IPv6 address</th>
    <th>2001:0db8:85a3:0000:0000:8a2e:0370:7334</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">Uppercase letters</th>
    <th>2001:0DB8:85A3:0000:0000:8A2E:0370:7334</th>
  </tr>
  <tr>
    <th> m </th>
    <th align="left"> ec_mac_t </th>
    <th align="left">Prints the given MAC address</th>
    <th>00:00:5e:00:53:af</th>
  </tr>
  <tr>
    <th> M </th>
    <th align="left"> ec_mac_t </th>
    <th align="left">Prints the given MAC address in CISCO®™ form</th>
    <th>0123.4567.89ab</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">Uppercase letters</th>
    <th>00:00:5E:00:53:AF</th>
  </tr>
</table>

# ↩️ Return Value
Unlike the standard C printf function, this function has no return values. The calculation of the return value is eliminated in favor of speed.

The function that returns the printed number of characters will be implemented in the future releases. (It will be called ec_nprintf)

# 💡 Example

```c
/* ec_printf example */
#include <ec/io.h>

int main()
{
    ec_printf ("Characters: %c %c \n", 'a', 65);
    ec_printf ("Decimals: %d %ld\n", 1977, 650000L);
    ec_printf ("Preceding with blanks: %10d \n", 1977);
    ec_printf ("Preceding with zeros: %010d \n", 1977);
    ec_printf ("Some different radices: %d %x %o %x %o \n", 100, 100, 100, 100, 100);
    ec_printf ("floats: %4.2f %+.0e %E \n", 3.1416, 3.1416, 3.1416);
    ec_printf ("%s \n", "A string");
    return 0;
}
```

Output:
```
Characters: a A 
Decimals: 1977 650000
Preceding with blanks:       1977 
Preceding with zeros:       1977 
Some different radices: 100 64 144 64 144 
floats: 3.14 3.0 3.141599 
A string
```

# ⏱️ Benchmark
The function "ec_performance_compare" from <ec/benchmark/compare.h> has been used to compare the performance "ec_printf" VS the standard "printf" functions. 15,000,000 iterations is used for each benchmark.

<p align="center"><img src="https://quickchart.io/chart?backgroundColor=rgb(200,200,200)&c=%7B%0A%20%20type%3A%20%27radar%27%2C%0A%20%20data%3A%20%7B%0A%20%20%20%20labels%3A%20%5B%0A%20%20%20%20%20%20%5B%27Constant%20strings%27%2C%20%27no%20formatting%27%5D%2C%0A%20%20%20%20%20%20%27Floating%20Point%27%2C%0A%20%20%20%20%20%20%27Complex%20formatting%27%2C%0A%20%20%20%20%5D%2C%0A%20%20%20%20datasets%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27ECLibC%20ec_printf%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(192%2C%2018%2C%20213%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(192%2C%2018%2C%20213)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(230%2C%2018%2C%20255)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B2.26%2C%203.6%2C%203.1%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27GLibC%20printf%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(54%2C%20162%2C%20235%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B0.97%2C%208.9%2C%205.0%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%5D%2C%0A%20%20%7D%2C%0A%20%20options%3A%20%7B%0A%20%20%20%20title%3A%20%7B%0A%20%20%20%20%20%20display%3A%20true%2C%0A%20%20%20%20%20%20text%3A%20%5B%2715%2C000%2C000%20iterations%27%2C%20%27Unit%3A%20Seconds%20-%20Less%20is%20better%27%5D%2C%0A%20%20%20%20%7D%2C%0A%20%20%7D%2C%0A%7D%0A" /></p>

<p align="center"><img src="https://quickchart.io/chart?backgroundColor=rgb(200,200,200)&c=%7B%0A%20%20type%3A%20%27radar%27%2C%0A%20%20%20%20backgroundColor%3A%20%27rgba(255%2C%2099%2C%20132%2C%200.2)%27%2C%0A%20%20data%3A%20%7B%0A%20%20%20%20labels%3A%20%5B%0A%20%20%20%20%20%20%5B%27Constant%20strings%27%2C%20%27no%20formatting%27%5D%2C%0A%20%20%20%20%20%20%27Floating%20Point%27%2C%0A%20%20%20%20%20%20%27Complex%20formatting%27%2C%0A%20%20%20%20%5D%2C%0A%20%20%20%20datasets%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27eclibc%20-%20ec_printf%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(233%2C%2017%2C%20213%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(233%2C%2017%2C%20213)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(199%2C%2019%2C%20149)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B2.261111%2C%202.909315%2C%203.188594%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27glibc%20-%20printf%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(54%2C%20162%2C%20235%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B0.975450%2C%204.369055%2C%205.053090%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%5D%2C%0A%20%20%7D%2C%0A%20%20options%3A%20%7B%0A%20%20%20%20title%3A%20%7B%0A%20%20%20%20%20%20display%3A%20true%2C%0A%20%20%20%20%20%20text%3A%20%5B%2715%2C000%2C000%20iterations%27%2C%20%27Unit%3A%20Seconds%20-%20Less%20is%20better%27%5D%2C%0A%20%20%20%20%7D%2C%0A%20%20%7D%2C%0A%7D%0A" /></p>

## 📄 Comparison log output

### Constant strings - no formatting

As you can see, the only downfall of ec_printf compared to the standard printf is printing constant strings, in which, the standard printf function performs more than 2x faster.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
```

```
Comparison test results:
	Iterations: 15000000
	GLibC printf:
		Start:	Tue Aug  9 23:03:33 2022
		Finish:	Tue Aug  9 23:03:34 2022
		Elapsed time: 975450[us]
	ECLibC ec_printf:
		Start:	Tue Aug  9 23:03:34 2022
		Finish:	Tue Aug  9 23:03:36 2022
		Elapsed time: 2261111[us]
	GLibC printf is 231.8018350505% faster than ECLibC ec_printf.
```

### Floating Point formatting 

When it comes to formatting and putting arguments inside a format string, even though ec_printf is considering WAY more variables than the standard printf function, ec_printf works 2.4-2.7x faster than the standard printf function.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
ec_fprintf(NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
```

```
Comparison test results:
    Iterations: 15000000
	GLibC printf:
		Start:	Wed Aug 10 17:36:07 2022
		Finish:	Wed Aug 10 17:36:16 2022
		Elapsed time: 8952455[us]
	ECLibC ec_printf:
		Start:	Wed Aug 10 17:36:16 2022
		Finish:	Wed Aug 10 17:36:19 2022
		Elapsed time: 3605055[us]
	ECLibC ec_printf is 248.3306079934% faster than GLibC printf.
```

### Complex formatting

Complex formatting and padding and having many specifiers inside the format string is the down fall of the standard printf function and it is where ec_printf function can perform 1.5-1.6x faster while delivering more functionality.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
ec_fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
	Iterations: 15000000
	GLibC printf:
		Start:	Tue Aug  9 23:02:00 2022
		Finish:	Tue Aug  9 23:02:05 2022
		Elapsed time: 5053090[us]
	ECLibC ec_printf:
		Start:	Tue Aug  9 23:02:05 2022
		Finish:	Tue Aug  9 23:02:08 2022
		Elapsed time: 3188594[us]
	ECLibC ec_printf is 158.4739229893% faster than GLibC printf.
```
