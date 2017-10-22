Guideline for one-liners in Linux-shell-base.

1. [General](https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-one_liners#general)  
2. [Format](https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-one_liners#format)  
3. [Code style](https://github.com/linux-shell-base/linux-shell-base/wiki/Guideline-for-one_liners#code-style)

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

##### Variables

* A variable name uses acronyms whenever possible.

---

*All other code style rules are up to the contributor.*
