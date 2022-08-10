# Function: ec_printf_safe
<img src="https://img.shields.io/badge/Header-%3Cec%2Fio.h%3E-blueviolet" height="30" /><br />
<img src="https://img.shields.io/badge/Syntax-void%20ec__printf__safe%28const%20char%20%2A%20format%2C%20...%29%3B-26A269" height="30" /><br />
<img src="https://img.shields.io/badge/Brief%E3%85%A4-Print%20formatted%20data%20to%20the%20standard%20output.-5E5086" height="30" /><br />

Writes the string pointed by format to the standard output. If format includes format specifiers (sub-sequences beginning with `%`), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers.

The main difference between ec_printf and the standard printf is the addition of new formats and the possibility of adding new formats on all platforms and all compilers, not just GNU GCC compiler.

To use eclibc additional formats, the format should be a sub-sequence beginning with `%!`

This function is a slower, but thread safe version of [ec_printf](https://github.com/ExoticCandyC/eclibc/wiki/ec_printf:-introduction-and-benchmark).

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
    ec_printf_safe ("Characters: %c %c \n", 'a', 65);
    ec_printf_safe ("Decimals: %d %ld\n", 1977, 650000L);
    ec_printf_safe ("Preceding with blanks: %10d \n", 1977);
    ec_printf_safe ("Preceding with zeros: %010d \n", 1977);
    ec_printf_safe ("Some different radices: %d %x %o %x %o \n", 100, 100, 100, 100, 100);
    ec_printf_safe ("floats: %4.2f %+.0e %E \n", 3.1416, 3.1416, 3.1416);
    ec_printf_safe ("%s \n", "A string");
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

## 📄 ec_printf_safe VS ec_printf

<p align="center"><img src="https://quickchart.io/chart?c=%7B%0A%20%20"type"%3A%20"horizontalBar"%2C%0A%20%20"data"%3A%20%7B%0A%20%20%20%20"datasets"%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20"fill"%3A%20true%2C%0A%20%20%20%20%20%20%20%20"spanGaps"%3A%20false%2C%0A%20%20%20%20%20%20%20%20"lineTension"%3A%200.4%2C%0A%20%20%20%20%20%20%20%20"pointRadius"%3A%203%2C%0A%20%20%20%20%20%20%20%20"pointHoverRadius"%3A%203%2C%0A%20%20%20%20%20%20%20%20"pointStyle"%3A%20"circle"%2C%0A%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20"barPercentage"%3A%200.9%2C%0A%20%20%20%20%20%20%20%20"categoryPercentage"%3A%200.8%2C%0A%20%20%20%20%20%20%20%20"data"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20821419%2C%0A%20%20%20%20%20%20%20%20%20%203784767%2C%0A%20%20%20%20%20%20%20%20%20%204838497%2C%0A%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20"type"%3A%20"horizontalBar"%2C%0A%20%20%20%20%20%20%20%20"label"%3A%20"ec_printf"%2C%0A%20%20%20%20%20%20%20%20"borderColor"%3A%20"rgba(192%2C%2018%2C%20213)"%2C%0A%20%20%20%20%20%20%20%20"backgroundColor"%3A%20"rgba(192%2C%2018%2C%20213%2C%200.5)"%2C%0A%20%20%20%20%20%20%20%20"borderWidth"%3A%203%2C%0A%20%20%20%20%20%20%20%20"hidden"%3A%20false%2C%0A%20%20%20%20%20%20%20%20"xAxisID"%3A%20"X1"%2C%0A%20%20%20%20%20%20%20%20"yAxisID"%3A%20null%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20"fill"%3A%20true%2C%0A%20%20%20%20%20%20%20%20"spanGaps"%3A%20false%2C%0A%20%20%20%20%20%20%20%20"lineTension"%3A%200.4%2C%0A%20%20%20%20%20%20%20%20"pointRadius"%3A%203%2C%0A%20%20%20%20%20%20%20%20"pointHoverRadius"%3A%203%2C%0A%20%20%20%20%20%20%20%20"pointStyle"%3A%20"rect"%2C%0A%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20"barPercentage"%3A%200.9%2C%0A%20%20%20%20%20%20%20%20"categoryPercentage"%3A%200.8%2C%0A%20%20%20%20%20%20%20%20"data"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20825061%2C%0A%20%20%20%20%20%20%20%20%20%204324475%2C%0A%20%20%20%20%20%20%20%20%20%205564501%0A%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20"type"%3A%20"horizontalBar"%2C%0A%20%20%20%20%20%20%20%20"label"%3A%20"ec_printf_safe"%2C%0A%20%20%20%20%20%20%20%20"borderColor"%3A%20"rgba(54%2C%20162%2C%20235)"%2C%0A%20%20%20%20%20%20%20%20"backgroundColor"%3A%20"rgba(54%2C%20162%2C%20235%2C%200.5)"%2C%0A%20%20%20%20%20%20%20%20"borderWidth"%3A%203%2C%0A%20%20%20%20%20%20%20%20"hidden"%3A%20false%2C%0A%20%20%20%20%20%20%20%20"yAxisID"%3A%20"Y1"%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%5D%2C%0A%20%20%20%20"labels"%3A%20%5B%0A%20%20%20%20%20%20"Constant%20String"%2C%0A%20%20%20%20%20%20"Floating%20Point%20formatting"%2C%0A%20%20%20%20%20%20"Complex%20formatting"%0A%20%20%20%20%5D%0A%20%20%7D%2C%0A%20%20"options"%3A%20%7B%0A%20%20%20%20"title"%3A%20%7B%0A%20%20%20%20%20%20"display"%3A%20false%2C%0A%20%20%20%20%20%20"position"%3A%20"top"%2C%0A%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20"fontStyle"%3A%20"bold"%2C%0A%20%20%20%20%20%20"padding"%3A%2010%2C%0A%20%20%20%20%20%20"lineHeight"%3A%201.2%2C%0A%20%20%20%20%20%20"text"%3A%20"Chart%20title"%0A%20%20%20%20%7D%2C%0A%20%20%20%20"layout"%3A%20%7B%0A%20%20%20%20%20%20"padding"%3A%20%7B%0A%20%20%20%20%20%20%20%20"left"%3A%2010%2C%0A%20%20%20%20%20%20%20%20"right"%3A%2010%2C%0A%20%20%20%20%20%20%20%20"top"%3A%2010%2C%0A%20%20%20%20%20%20%20%20"bottom"%3A%2010%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%2C%0A%20%20%20%20"legend"%3A%20%7B%0A%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20"position"%3A%20"bottom"%2C%0A%20%20%20%20%20%20"align"%3A%20"center"%2C%0A%20%20%20%20%20%20"fullWidth"%3A%20true%2C%0A%20%20%20%20%20%20"reverse"%3A%20false%2C%0A%20%20%20%20%20%20"labels"%3A%20%7B%0A%20%20%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%2C%0A%20%20%20%20%20%20%20%20"padding"%3A%2010%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%2C%0A%20%20%20%20"scales"%3A%20%7B%0A%20%20%20%20%20%20"xAxes"%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20"id"%3A%20"X1"%2C%0A%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20"position"%3A%20"bottom"%2C%0A%20%20%20%20%20%20%20%20%20%20"type"%3A%20"linear"%2C%0A%20%20%20%20%20%20%20%20%20%20"stacked"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20"time"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"unit"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"stepSize"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"displayFormats"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"millisecond"%3A%20"h%3Amm%3Ass.SSS%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"second"%3A%20"h%3Amm%3Ass%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"minute"%3A%20"h%3Amm%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"hour"%3A%20"hA"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"day"%3A%20"MMM%20D"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"week"%3A%20"ll"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"month"%3A%20"MMM%20YYYY"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"quarter"%3A%20"%5BQ%5DQ%20-%20YYYY"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"year"%3A%20"YYYY"%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"distribution"%3A%20"linear"%2C%0A%20%20%20%20%20%20%20%20%20%20"gridLines"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"color"%3A%20"rgba(0%2C%200%2C%200%2C%200.1)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineWidth"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawBorder"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawOnChartArea"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawTicks"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"tickMarkLength"%3A%2010%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineWidth"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineColor"%3A%20"rgba(0%2C%200%2C%200%2C%200.25)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineBorderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"angleLines"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"color"%3A%20"rgba(0%2C%200%2C%200%2C%200.1)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineWidth"%3A%201%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"pointLabels"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2010%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"ticks"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"padding"%3A%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"stepSize"%3A%20null%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"minRotation"%3A%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"maxRotation"%3A%2050%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"mirror"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"reverse"%3A%20false%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"scaleLabel"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"labelString"%3A%20"Axis%20label"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineHeight"%3A%201.2%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"padding"%3A%204%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20"yAxes"%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20"id"%3A%20"Y1"%2C%0A%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20"position"%3A%20"left"%2C%0A%20%20%20%20%20%20%20%20%20%20"type"%3A%20"category"%2C%0A%20%20%20%20%20%20%20%20%20%20"stacked"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20"time"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"unit"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"stepSize"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"displayFormats"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"millisecond"%3A%20"h%3Amm%3Ass.SSS%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"second"%3A%20"h%3Amm%3Ass%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"minute"%3A%20"h%3Amm%20a"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"hour"%3A%20"hA"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"day"%3A%20"MMM%20D"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"week"%3A%20"ll"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"month"%3A%20"MMM%20YYYY"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"quarter"%3A%20"%5BQ%5DQ%20-%20YYYY"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20"year"%3A%20"YYYY"%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"distribution"%3A%20"linear"%2C%0A%20%20%20%20%20%20%20%20%20%20"gridLines"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"color"%3A%20"rgba(0%2C%200%2C%200%2C%200.1)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineWidth"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawBorder"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawOnChartArea"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"drawTicks"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"tickMarkLength"%3A%2010%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineWidth"%3A%201%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineColor"%3A%20"rgba(0%2C%200%2C%200%2C%200.25)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"zeroLineBorderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"angleLines"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"color"%3A%20"rgba(0%2C%200%2C%200%2C%200.1)"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"borderDash"%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%200%0A%20%20%20%20%20%20%20%20%20%20%20%20%5D%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineWidth"%3A%201%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"pointLabels"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2010%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"ticks"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20true%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"padding"%3A%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"stepSize"%3A%20null%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"minRotation"%3A%200%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"maxRotation"%3A%2050%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"mirror"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"reverse"%3A%20false%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20"scaleLabel"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20"display"%3A%20false%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"labelString"%3A%20"Axis%20label"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"lineHeight"%3A%201.2%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontColor"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontFamily"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontSize"%3A%2012%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"fontStyle"%3A%20"normal"%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20"padding"%3A%204%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%2C%0A%20%20%20%20"plugins"%3A%20%7B%0A%20%20%20%20%20%20"datalabels"%3A%20%7B%0A%20%20%20%20%20%20%20%20"display"%3A%20false%2C%0A%20%20%20%20%20%20%20%20"align"%3A%20"center"%2C%0A%20%20%20%20%20%20%20%20"anchor"%3A%20"center"%2C%0A%20%20%20%20%20%20%20%20"backgroundColor"%3A%20"%23eee"%2C%0A%20%20%20%20%20%20%20%20"borderColor"%3A%20"%23ddd"%2C%0A%20%20%20%20%20%20%20%20"borderRadius"%3A%206%2C%0A%20%20%20%20%20%20%20%20"borderWidth"%3A%201%2C%0A%20%20%20%20%20%20%20%20"padding"%3A%204%2C%0A%20%20%20%20%20%20%20%20"color"%3A%20"%23666666"%2C%0A%20%20%20%20%20%20%20%20"font"%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20"family"%3A%20"sans-serif"%2C%0A%20%20%20%20%20%20%20%20%20%20"size"%3A%2010%2C%0A%20%20%20%20%20%20%20%20%20%20"style"%3A%20"normal"%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20"tickFormat"%3A%20""%0A%20%20%20%20%7D%2C%0A%20%20%20%20"cutoutPercentage"%3A%2050%2C%0A%20%20%20%20"rotation"%3A%20-1.5707963267948966%2C%0A%20%20%20%20"circumference"%3A%206.283185307179586%2C%0A%20%20%20%20"startAngle"%3A%20-1.5707963267948966%0A%20%20%7D%0A%7D" /></p>

```c
NulFile = fopen("/dev/null", "w");
ec_printf     (NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
ec_printf_safe(NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
```

```
Comparison test results:
	Iterations: 15000000
	ECLibC ec_printf:
		Start:	Wed Aug 10 18:39:47 2022
		Finish:	Wed Aug 10 18:39:50 2022
		Elapsed time: 3784767[us]
	ECLibC ec_printf_safe:
		Start:	Wed Aug 10 18:39:50 2022
		Finish:	Wed Aug 10 18:39:55 2022
		Elapsed time: 4324475[us]
	ECLibC ec_printf is 114.2600059660% faster than ECLibC ec_printf_safe.
```

## 📄 ec_printf_safe VS printf

The function "ec_performance_compare" from <ec/benchmark/compare.h> has been used to compare the performance "ec_printf_safe" VS the standard "printf" functions. 15,000,000 iterations is used for each benchmark.

<p align="center"><img src="https://quickchart.io/chart?backgroundColor=rgb(213,213,213)&c=%7B%0A%20%20type%3A%20%27radar%27%2C%0A%20%20data%3A%20%7B%0A%20%20%20%20labels%3A%20%5B%0A%20%20%20%20%20%20%5B%27Constant%20strings%27%2C%20%27no%20formatting%27%5D%2C%0A%20%20%20%20%20%20%27Floating%20Point%27%2C%0A%20%20%20%20%20%20%27Complex%20formatting%27%2C%0A%20%20%20%20%5D%2C%0A%20%20%20%20datasets%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27ECLibC%20ec_printf_safe%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(192%2C%2018%2C%20213%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(192%2C%2018%2C%20213)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(230%2C%2018%2C%20255)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B2.41%2C%204.4%2C%205.4%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20label%3A%20%27GLibC%20printf%27%2C%0A%20%20%20%20%20%20%20%20backgroundColor%3A%20%27rgba(54%2C%20162%2C%20235%2C%200.2)%27%2C%0A%20%20%20%20%20%20%20%20borderColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20pointBackgroundColor%3A%20%27rgb(54%2C%20162%2C%20235)%27%2C%0A%20%20%20%20%20%20%20%20data%3A%20%5B0.90%2C%208.8%2C%207.2%5D%2C%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%5D%2C%0A%20%20%7D%2C%0A%20%20options%3A%20%7B%0A%20%20%20%20title%3A%20%7B%0A%20%20%20%20%20%20display%3A%20true%2C%0A%20%20%20%20%20%20text%3A%20%5B%2715%2C000%2C000%20iterations%27%2C%20%27Unit%3A%20Seconds%20-%20Less%20is%20better%27%5D%2C%0A%20%20%20%20%7D%2C%0A%20%20%7D%2C%0A%7D%0A" /></p>

### 📄 Comparison log output

### Constant strings - no formatting

As you can see, the only downfall of ec_printf_safe compared to the standard printf is printing constant strings, in which, the standard printf function performs more than 2.5x faster.

```c
NulFile = fopen("/dev/null", "w");
       fprintf(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
ec_printf_safe(NulFile, "Hello! This is a string with some 13.45 double and some 16 int and some 12 unsigned numbers.\r\n");
```

```
Comparison test results:
	Iterations: 15000000
	GLibC printf:
		Start:	Wed Aug 10 18:01:57 2022
		Finish:	Wed Aug 10 18:01:58 2022
		Elapsed time: 291883[us]
	ECLibC ec_printf:
		Start:	Wed Aug 10 18:01:58 2022
		Finish:	Wed Aug 10 18:01:58 2022
		Elapsed time: 819259[us]
	GLibC printf is 280.6806151779% faster than ECLibC ec_printf.
```

### Floating Point formatting 

When it comes to formatting and putting arguments inside a format string, even though ec_printf_safe is considering WAY more variables than the standard printf function, ec_printf_safe works 1.7-2.2x faster than the standard printf function.

```c
NulFile = fopen("/dev/null", "w");
       fprintf(NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
ec_printf_safe(NulFile, "Hello! This is a %s with some %.6f double and some %.1f float and some other %.1f float numbers.\r\n", "string", 13.45, 16.F, 12.F);
```

```
Comparison test results:
	Iterations: 15000000
	GLibC printf:
		Start:	Wed Aug 10 17:35:07 2022
		Finish:	Wed Aug 10 17:35:16 2022
		Elapsed time: 8852196[us]
	ECLibC ec_printf_safe:
		Start:	Wed Aug 10 17:35:16 2022
		Finish:	Wed Aug 10 17:35:21 2022
		Elapsed time: 4404184[us]
	ECLibC ec_printf_safe is 200.9951446170% faster than GLibC printf.
```

### Complex formatting

Complex formatting and padding and having many specifiers inside the format string is the down fall of the standard printf function and it is where ec_printf_safe function can perform 1.2-1.4x faster while delivering more functionality.

```c
NulFile = fopen("/dev/null", "w");
       fprintf(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
ec_printf_safe(NulFile, "Hello! This is a %20.20s with some %13.13f double and some %20.20d int and some %20.20u unsigned numbers.\r\n", "string", 13.45, 16, 12);
```

```
Comparison test results:
	Iterations: 15000000
	GLibC printf:
		Start:	Wed Aug 10 17:30:16 2022
		Finish:	Wed Aug 10 17:30:23 2022
		Elapsed time: 7239395[us]
	ECLibC ec_printf_safe:
		Start:	Wed Aug 10 17:30:23 2022
		Finish:	Wed Aug 10 17:30:29 2022
		Elapsed time: 5438835[us]
	ECLibC ec_printf_safe is 133.1056191261% faster than GLibC printf.
```
