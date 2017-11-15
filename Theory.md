
The illustration below shows the architecture-specificity of software, the extent to which its principles lose correlation with the UNIX philosophy, in multiple paradigms of the application layer.

Software is based on architecture, however, computing comes down to 1s and 0s. The objective of Linux-shell-base is to dissociate the architecture of software from general computing. In other words, it allows computing to be focused on problems based on new solutions rather than those based on software architecture. It achieves this by providing solutions that respect the UNIX philosophy and adhere to the following two principles:

1. Solve a problem having only one possible solution with respect to all possible implementations.
2. Respect one or more other application layer paradigm(s) (i.e. the philosophy of computing).

# Examples

1. **Run a command in a terminal emulator from other software.** Both of these have architecture. This solution breaks down their architectures with respect to the UNIX philosophy, making them more irrelative to computing.

2. **Find a file recursively and change to its directory.** This solution breaks down the architecture of two foundational layers/paradigms of computing: opearting system tools (as it requires the GNU cd command) and file management, making their architectures more irrelative to computing.

3. **Generic RDBMS functions for MySQL.** These functions solve problems based on core principles of an RDBMS database with respect to the philosophy of computing, making the architecture of MySQL more irrelative to computing.

<div align='center'>
  <img src='https://raw.githubusercontent.com/linux-shell-base/linux-shell-base/images/architecture-specificity-diagram.png' width='100%' alt='architecture-specificity-diagram.png'>
</div>
