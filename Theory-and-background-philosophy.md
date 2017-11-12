
# Theory

The illustration below shows software architecture-specificity, the extent to which principles of software lose correlation with the UNIX philosophy, in multiple paradigms of the application layer.

Software is based on architecture, however, computing comes down to 1s and 0s. Linux-shell-base aims to make general computing efficient by disassociating the architecture of software from computing. In other words, its aim is to allow computing to be focused on solving new problems rather than those based on software architecture. It achieves this by providing solutions for free/libre and open source software that respect the UNIX philosophy and adhere to the following two principles:

1. Solve a problem having only one possible solution with respect to all possible implementations.
2. Respect one or more other application layer paradigm(s) (i.e. the philosophy of computing).

## Examples

1. **Run a command in a terminal emulator from other software.** Both of these have architecture. This solution breaks their architectures down with respect to the UNIX philosophy, making them more irrelative to computing.

2. **Find a file recursively and move to its directory.** This solution breaks down the architecture of two foundational layers/paradigms of computing, opearting system tools (as it requires the GNU cd command) and file management, making their architectures more irrelative to computing.

3. **Generic RDBMS/SQL functions for MySQL.** Such functions relate to the UNIX philosophy as they are a foundational part of computing. As a result, they make the architecture of MySQL more irrelative to computing.

<div align='center'>
  <img src='https://raw.githubusercontent.com/linux-shell-base/linux-shell-base/images/architecture-specificity-diagram.png' width='100%' alt='architecture-specificity-diagram.png'>
</div>

# Background philosophy

## Introduction

*In 1961, NASA set out on a mission to send a manned rocket to the moon, Apollo 11, however, the calculations were far too complex to do by hand. As a result, NASA designed the Apollo Guidance Computer to do these calculations. In the modern day, a typical smartphone is millions times faster than NASA's computers were in 1969. Considering the math NASA had done with these computers, there should be more software developed today than there is, however, it is difficult as an individual has to spend a significant amount of time learning the architure of a piece of software to use it. In other words, general computing today is not efficient and the reason is that the UNIX philosophy is absent in software.*

## Main

In the 1970's, before major projects like MySQL, JBoss and Android existed, creators of the UNIX operating system *(the root of most operating systems in the world)* believed that software should work together and be easily usable. Today, it is mostly impossible for an individual to develop a major search engine, video game, computational tool or anything because software is difficult to use. The reason for this is that software is non-communcable as it is built with specifiic architecture. An individual has to learn the different paradigms of software to develop software, including, for example, the aspects of an API, fundamental principles of a programming language or layers of a database. Most individuals do not have the time to learn these paradigms.

The problem is that the UNIX philosophy is absent in software. Consequently, general computing is inefficient. Even though architecture is an inevitable part of software, it is irrelative to the philosophy of computing and an obstacle to efficient software development. To be able to use and develop software efficiently, the UNIX philosophy must be revived in it.
