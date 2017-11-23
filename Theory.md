
Computing comes down to 1s and 0s, from applications to programming languages to interpreters. Software architecture can be reduced down to 1s and 0s because it is founded on multi-level concepts of computing. Specific architecture is good for applications, however, it does not correspond with the UNIX philosophy. As a result, it only impairs efficiency in the context of general-purpose computing. In this context, specific architecture requires an individual to solve architecture-specific problems respecting the UNIX philosophy to develop software (or just compute) efficiently. This includes, for example, learning the options of a file utility program to find a file recursively or a database's (e.g. MySQL) implementation of the relational database management system (RDBMS) to perform basic RDBMS actions (e.g. creating and deleting a database and creating foreign keys).

The objective of Linux-shell-base is to dissociate the architecture of free/libre and open source software from general-purpose computing. It provides shell solutions that break down the specific architecture of software to make general-purpose computing efficient. These solutions adhere to one principle: respect the UNIX philosophy. As software architecture is founded on multi-level concepts of computing, it is possible to completely dissociate it from general-purpose computing with a resource of shell solutions respecting the UNIX philosophy.

# Examples

1. **Find all files matching a name recursively.** This problem is founded on a core aspect of all file management systems: the relationship between files and directories. To solve it, a file search program is needed, such as GNU *find*. *Find* can solve this problem with the following command:

    `find <directory to search> -type f "*<file name>*"`  
&ensp;  
As *find* searches for files and directories by default, the option `-type f` is used to find only files. Importantly, it is specific to the architecture of *find*. Nonetheless, this solution respects the UNIX philosophy as it solves a problem based on a basic concept of computing: file management. As a result, it dissociates the architecture of GNU *find* from general-purpose computing.

2. **Execute a command in a terminal emulator (from other software).** Application windows are implemented in practically all operating systems and a good representation of what applications are, programs that accomplish specific tasks and mainly do not communicate with each other. As a result, application windows are a basic concept of computing and therefore, problems based on this concept respect the UNIX philosophy. These problems include application communicability, which is still beneficial in several cases despite the specific use cases of applications. One such problem is executing a command in a terminal emulator (from other software). As a solution to this problem respects the UNIX philosophy, it dissociates the architecture of the X Window System from general-purpose computing.

3. **RDBMS function for a database project (e.g. MySQL).** The relational database management system (RDBMS) is the most commonly used database management system and as a result, a basic concept of computing. Some of the problems relating to it are creating, deleting and exporting databases and droping and clearing data from tables. Many database projects implement the RDBMS, however, each has its own implementation and as a result, solves these problems differently. As the RDBMS is a basic concept of computing, RDBMS solutions for these different database projects respect the UNIX philosophy and therefore dissociate their architecture from general-purpose computing.

# Illustration

The following illustration shows the architecture-specificity of software, the extent to which its principles lose correlation with the UNIX philosophy, of sections of multiple paradigms of the application layer. It includes example solutions that adhere to the principles listed above. *(Note: It is still being worked on).*
<br><br>

<div align='center'>
  <img src='https://raw.githubusercontent.com/linux-shell-base/linux-shell-base/images/architecture-specificity-diagram.png' width='100%' alt='architecture-specificity-diagram.png'>
</div>
