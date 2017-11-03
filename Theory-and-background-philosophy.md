
# Theory

The following is the theory and an illustration for the philosophy of Linux-shell-base. The illustration shows the general architecture-specificity of software, the extent to which its principles lose correlation with the UNIX philosophy, in multiple paradigms of the application layer.

Software is based on architecture, however, computing comes down to 1s and 0s. Therefore, the architecture-specific principles of software can theoretically be diminished. Linux-shell-base aims to accomplish this in the application layer with solutions for the foundation of computing adhering to the following two principles:

1. Solve a problem having only one possible solution with respect to all possible implementations.
2. Respect one or more other application layer paradigm(s) (i.e. the philosophy of computing).

To give an example, a missing solution in file management, a foundational layer/paradigm of computing, is moving to the directory of a found file. Such a solution diminishes architecture-specific principles as it coincides with two paradigms of the application layer: operating system tools (as it requires the GNU cd command) and file management.

<div align='center'>
  <img src='https://raw.githubusercontent.com/linux-shell-base/linux-shell-base/images/architecture-specificity-diagram.png' width='100%' alt='architecture-specificity-diagram.png'>
</div>
<br>

# Background philosophy

*In 1961, NASA set out on a mission to send a manned rocket to the moon, Apollo 11, however, the calculations were far too complex to do by hand. As a result, NASA designed the Apollo Guidance Computer to do these calculations. In the modern day, a typical smartphone is millions times faster than NASA's computers were in 1969. Considering the math NASA had done with these computers, there should be more software developed today than there is, however, it is difficult as an individual has to spend a significant amount of time learning the architure of a piece of software to use it. In other words, general computing today is not efficient. The reason is that the the UNIX philosophy is absent in software.*

In the 1970's, before major projects like MySQL, JBoss and Android existed, creators of the UNIX operating system *(the root of most operating systems in the world)* and the UNIX philosophy believed that software should work together and be easily usable. Today, it is difficult and mostly impossible for an individual to develop a major search engine, video game, computational tool or anything because of the amount of time it takes to develop software. This is because the UNIX philosophy is absent in software. As a result, an individual must learn the architecture of the software he or she uses before developing software. This includes all aspects of an API, the fundamental principles of a programming language or all layers of a database project. Effective software, however, is developed efficiently.

Computing is entirely relative to time, which means it is all about efficiency. To make general computing efficient, the UNIX philosophy must be revived in free/libre and open source software.
