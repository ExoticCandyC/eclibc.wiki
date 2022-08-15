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
    <th>2001:db8:85a3:0:0:8a2e:370:7334</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="2">Uppercase letters</th>
    <th>2001:DB8:85A3:0:0:8A2E:370:7334</th>
  </tr>
  <tr>
    <th> M or m </th>
    <th align="left"> ec_mac_t </th>
    <th align="left">Prints the given MAC address</th>
    <th>00:00:5e:00:53:af</th>
  </tr>
  <tr>
    <th> C or c </th>
    <th align="left"> ec_mac_t </th>
    <th align="left">Prints the given MAC address in CISCO®™ form</th>
    <th>0123.4567.89ab</th>
  </tr>
  <tr>
    <th>Alternate</th>
    <th colspan="3">Gets a uint64_t value as the MAC address.</th>
  </tr>
</table>

# ↩️ Return Value
Unlike the standard C printf function, this function has no return values. The calculation of the return value is eliminated in favor of speed.

The function that returns the printed number of characters will be implemented in the future releases. (It will be called ec_nprintf)

# 💡 Example

```c
/* ec_printf example */
#include <ec/io.h>
#include <ec/types.h>
#include <ec/time.h>

int main()
{
    ec_printf ("Characters: %c %c \n", 'a', 65);
    ec_printf ("Decimals: %d %ld\n", 1977, 650000L);
    ec_printf ("Preceding with blanks: %10d \n", 1977);
    ec_printf ("Preceding with zeros: %010d \n", 1977);
    ec_printf ("Some different radices: %d %x %o\n", 100, 100, 100);
    ec_printf ("floats: %4.2f\n", 3.1416);
    ec_printf ("Width trick: %*d \n", 5, 10);
    ec_printf ("%s \n", "A string");
    ec_printf ("UTF Characters: %!U\n", 0x1F36C);
    ec_printf ("Boolean: %!B\n", true);
    ec_printf ("IPv4: %!^i\n", 0xC0A80101);

    ec_ipv6_t ipv6 =
    {
        .display_string.byte1 = 0x2001,
        .display_string.byte2 = 0x0db8,
        .display_string.byte3 = 0x85a3,
        .display_string.byte4 = 0x0000,
        .display_string.byte5 = 0x0000,
        .display_string.byte6 = 0x8a2e,
        .display_string.byte7 = 0x0370,
        .display_string.byte8 = 0x7334
    };
    ec_printf ("IPv6: %!I\n", ipv6);

    ec_ipv6_t ipv6_2 =
    {{ /* Reverses order of bytes */
        0x2001, 0x0db8, 0x85a3, 0x0000,
        0x0000, 0x8a2e, 0x0370, 0x7334
    }};
    ec_printf ("IPv6: %!I\n", ipv6_2);

    ec_printf ("GitHub Premium Support: %!11P\n", 18774484820);

    ec_mac_t mac;
    mac.MAC = 0xABCDE1ABCDE2;
    ec_printf ("MAC: %!m\r\n", mac);
    ec_printf ("MAC: %!^M\r\n", 0xABCDE1ABCDE2);
    ec_printf ("Cisco MAC: %!c\r\n", mac);
    ec_printf ("Cisco MAC: %!^C\r\n", 0xABCDE1ABCDE2);

    struct tm _time;
    _time.tm_hour = 13;
    _time.tm_min = 14;
    _time.tm_sec = 15;
    ec_printf ("Time: %!^t\n", _time);
    return 0;
}
```

Output:
```
Characters: a A 
Decimals: 1977 650000
Preceding with blanks:       1977 
Preceding with zeros:       1977 
Some different radices: 100 64 144
floats: 3.14
Width trick:    10 
A string 
UTF Characters: 🍬
Boolean: True
IPv4: 192.168.1.1
IPv6: 2001:db8:85a3:0:0:8a2e:370:7334
IPv6: 7334:370:8a2e:0:0:85a3:db8:2001
GitHub Premium Support: +18774484820
MAC: ab:cd:e1:ab:cd:e2
MAC: AB:CD:E1:AB:CD:E2
Cisco MAC: abcd.e1ab.cde2
Cisco MAC: ABCD.E1AB.CDE2
Time: 01:14:15 PM
```

# ⏱️ Benchmark
The function "ec_performance_compare" from <ec/benchmark/compare.h> has been used to compare the performance of "ec_printf" against the standard "printf" function. The test is comprised of 4 parts.<br />
1. Constant string printing: The compiler removes the printf call and directly prints the constant string on the chosen buffer.<br />
2. Floating point printing: Printing floating points and floating point calculations in general are one of the slowest tasks.<br />
3. Complex format printing: Mixing different specifier formats to get the average performance.<br />
4. All three tests at the same time together.

<p align="center"><img src="https://quickchart.io/chart/render/zm-e0a1167f-5307-4e65-bbff-56a5239e2119?f=.png" /></p>

## 📄 Comparison log output

### Constant strings - no formatting

Even though glibc `printf` has the courtesy of getting replaced by `puts` during the compile time, eclibc `ec_printf` does the optimization using pre-processor macros, to a point that it performs slightly faster than glibc `printf` since it will replace the calls inline and produces less assembly instructions. (but the time difference is totally negligible) 

To get the most accurate results, one billion iterations has been used.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
```

```
Comparison test results:
	Iterations: 1,000,000,000
	"glibc printf":
		Start:	Sat Aug 13 13:27:44 2022
		Finish:	Sat Aug 13 13:28:02 2022
		Elapsed time: 18,759,892[us]
	"eclibc ec_printf":
		Start:	Sat Aug 13 13:28:02 2022
		Finish:	Sat Aug 13 13:28:21 2022
		Elapsed time: 18,754,600[us]
	"eclibc ec_printf" is 0.0282170774% aka 1.00x faster than "glibc printf".
```

### Floating Point formatting 

Using highly optimized algorithms, `ec_printf` performs 2.77x faster when it comes to floating point formatting.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
ec_fprintf(NulFile, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
```

```
Comparison test results:
    Iterations: 50,000,000
    "glibc printf":
        Start:	Fri Aug 12 16:27:34 2022
        Finish:	Fri Aug 12 16:28:08 2022
        Elapsed time: 34,031,464[us]
    "eclibc ec_printf":
        Start:	Fri Aug 12 16:28:08 2022
        Finish:	Fri Aug 12 16:28:20 2022
        Elapsed time: 12,267,133[us]
    "eclibc ec_printf" is 177.4198665654% aka 2.77x faster than "glibc printf".
```

### Complex formatting

As you can see, on an average formatting task, `ec_printf` performs 25-30% faster than `printf`.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
ec_fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
    Iterations: 50,000,000
    "glibc printf":
        Start:	Fri Aug 12 16:20:58 2022
        Finish:	Fri Aug 12 16:21:22 2022
        Elapsed time: 24,174,984[us]
    "eclibc ec_printf":
        Start:	Fri Aug 12 16:21:22 2022
        Finish:	Fri Aug 12 16:21:42 2022
        Elapsed time: 19,504,381[us]
    "eclibc ec_printf" is 23.9464302917% aka 1.23x faster than "glibc printf".
```

### All three tests at the same time

This test is a good way to do the comparison on an average basis.

```c
NulFile = fopen("/dev/null", "w");
   fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
   fprintf(NulFile, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
   fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);

ec_fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_fprintf(NulFile, "Hello! This is a string with some %.6f double and some %.5f float and some other %.10f float numbers.\r\n", 13.45, 16.F, 12.F);
ec_fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
    Iterations: 100,000,000
    "glibc printf":
        Start:	Fri Aug 12 16:53:54 2022
        Finish:	Fri Aug 12 16:55:53 2022
        Elapsed time: 119,664,859[us]
    "eclibc ec_printf":
        Start:	Fri Aug 12 16:55:53 2022
        Finish:	Fri Aug 12 16:57:01 2022
        Elapsed time: 67,217,749[us]
    "eclibc ec_printf" is 78.0256863407% aka 1.78x faster than "glibc printf".
```
