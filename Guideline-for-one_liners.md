Guideline for one-liners in *Linux-shell-base*.

1. [General][general]  
2. [Format][format]  
3. [Code style][code-style]

# General

#### A one-liner ...

* has a description.
* is continued on a single line *(for easy maintenance of layout when copying and pasting to a script or terminal)*.

# Format

One-liner files are created in the following format:  
*(Note: Any section in addition to Description is included if necessary)*

```bash
# Description
one-liner

# Description
one-liner

# Description
# Note: Note
one-liner
```

* Any other documentation section is included if necessary.

---

*For an example, see [one-liners-linux-output_only-single-value.bash](https://github.com/linux-shell-base/linux-shell-base/blob/master/one-liners/one-liners-linux-output_only-single-value.bash).*

# Code style

## General

##### Lines and indentation

* Spaces are used for all whitspace.

##### Variables

* A variable name uses acronyms whenever possible.

##### Strings

* Single quotes are used when possible.

## Bash

##### Variables

* A non-global variable inside a function is declared local.
* A variable in an arithmetic expression is called without brackets *(e.g. `$((numEntries - count))`, not `$((${numEntries} - ${count}))`)*.
* An argument variable *(e.g. `${1}`)* is used directly rather than being assigned to a new variable when possible.

##### Conditionals

* A single bracket conditional is used when possible.

##### Other

* A parameter expansion or command substitution is quoted unless otherwise required.

---

*All other code style rules are up to the contributor. They are reviewed however.*



[general]: https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-One-Liners#general
[format]: https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-One-Liners#format
[code-style]: https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-One-Liners#code-style