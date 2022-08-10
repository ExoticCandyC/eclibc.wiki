![alt text](https://raw.githubusercontent.com/ExoticCandyC/eclibc/master/media/banner.png)

# What is the ECC project?

ECC project is a collection of softwares, libraries and APIs aimed at making efficient, customizable and fast programs written in C language. ECC project is not aimed at any single target architecture and these tools can be used on any target that supports standard C. The core heart of the ECC project is it's own standard C library, called **eclibc**.

# Why **eclibc** instead of the standard **glibc**?

To achieve target neutrality, ECC project left the standard C library and made a new, optimized and portable C library called **eclibc** (ExoticCandy C Library) as opposed to the standard glibc. (GNU C Library) Every syntax inside the eclibc is unified between all platforms.

For example, the glibc's printf, has it's own understanding of data size, which is based on the target architecture. So, while uint32_t is a 32bit unsigned integer among all targets, printf expects "%lu" for it on 16bit targets, while it expects "%u" on 32bit and 64bit targets. This will lead to two scenarios:

1. As we have seen in lots of portable, target neutral projects, the programmer needs to write macros to change the formatting string based on the compiler and architecture. A good example is the "CycloneTCP" project, or this project on early versions. (Those macros are still available under <ec/legacy/printf.h>)

2. The programmer has to keep type casting their data to match the needs of each compiler and or target architecture.

But the ec_printf on the other hand, is totally unified in the sense of how it handles data sizes. %hu is always an 8bit unsigned integer, %u is always a 16bit unsigned integer, %lu is always a 32bit unsigned integer, and %llu is always a 64bit unsigned integer. No matter which compiler or which target architecture you are using.

Beside portability, eclibc offers optimization and faster code as opposed to glibc. As an example, when printing a text that contains a modest amount of formatting, ec_printf performs up to 70% faster than standard printf.

# Feature rich library

Unlike libraries like boost for C++ or most python libraries, eclibc has a clear goal of achieving the most optimized code possible. 

In terms of speed, code size, memory management and memory usage, this library has gone through heavy and strict testings.

* **Performance**

As you can see, this library has built-in bench-marking tools available. They are used to compare the performance of eclibc functions against their glibc equivalents, using more than 100 million iterations, accurate statistics have been generated and using those, the functions have been optimized as much as possible in the given time spent for the said function.

* **Memory Management**

The most important aspect of any programming project is memory management. The matter of how you will form your data structures and how you form the relationships between those data structures. Making sure you have no memory leakage, no unnecessary footprint on stack or heap memory, the right attributes for each variable and function (attributes like restrict, volatile, static, hot, cold, no-inline, always-inline) , is all a part of making a valuable block of code. In case of memory management, **valgrind** has been used to carefully monitor every aspect of the library's memory management.

* **Code Size**

When having 16bit micro-controllers as a target, you have to care about how big your code's footprint is on the program memory. I work as a freelance programmer, mainly designing network enabled hardware targeting "PIC24FJ256GA106" which comes with comes with 256 KB of program memory and 16 KB of SRAM. And this library is what I have used on those projects the past years and now I have decided to make this library a free and open-source library. Code size is easily comparable by building the same code against other libraries and this library.

* **Memory Usage**

Just like code size, memory usage and the code's foot print on RAM/SRAM is an important aspect when you are working with low end targets such as embedded systems. No matter if you have a super-computer with a dozen terabytes of RAM, or you have a small 16bit micro-controller target with as low as 3 KB of SRAM, this library ensures you wont use the heap and stack size any more than you actually need, and promises the same results on both targets. (of course the difference between CPU clock rate should be considered here)

