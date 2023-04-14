# General policies for contributing

Try to address first and foremost issues with high priority, or stuff specified in one of the [next milestones](https://github.com/iScsc/wiresmash/milestones).

Beginners, you can have a look at [issues labelled with "good first issue"](https://github.com/iScsc/wiresmash/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

Do not forget to read the documentation section before submitting any code, and at least the variable naming section of coding conventions!

## Issues, feature requests

Issues name should be clear and follow the following pattern : Type - Title. Type can be any of Feature/Bug/Request. Feature is reserved to maintainers for future features. Use bug to report bugs, and request to make suggestions. 

Ideally, every new feature should be linked to an issue (for project management purpose). The 'enhancement' tag is reserved to new things (for the repo/build/code).

Priority is decided by maintainers to meet milestones and according to severity; ie hard stuff should be high priority, to have time to fix bugs and/or think about the code.

## Reporting bugs

If you ever encounter a bug while building, playing or doing anything else, do not hesitate to create an issue! Double-check that the bug has not been reported yet to avoid duplicates! Unexpected behaviour such as sudden frame drops might also be due to bugs, so feel free to make issues for them too!

When reporting a bug, please state as many information as possible. Non-exhaustive list of things that are nice to have in a bug issue:
* If built from source (IBFS), compiler and compiler version
* IBFS, versions of all the dependencies (SMFL so far)
* IBFS, CMake version
* OS you are using
* SMFL binaries version

Screnshots, videos, logs, detailled information on what happened before/after, expected behaviour, etc... are also nice to have! And if you have any clue on what might be happening, do not hesitate to plug it in too!

## Branching, forking, PRs
To add a contribution to the project, first create a fork of it, then a branch. If possible, stick to the github default branch naming for issues (number-plain-text-of-issue, aka 13-improve-readme for issue 13 named "Improve Readme"). 

For new features not assigned to an issue, replace the number by 'feature'.

PRs will **not** be assigned or treated if they don't pass tests ran by Github actions (unless exception). 

## Project management:
See the project page for wiresmash [here](https://github.com/orgs/iScsc/projects/3/).

* "not planned" by default
* todo if someone has been assigned
* in progress if a PR/draft PR has been opened
* PR and issue goes to "in review" once reviewers have been assigned
* up to 3 active issues (and their PRs) and/or PR for new feature, per person
* 1-2 reviewers per PR, depending on size and importance

# Code conventions

SOON: formatting will be handled by some sort of formatting, either as a Github action or a pre/post-commit/push hook. While we wait for this, here are some formatting guidelines:

## Variable naming

Try to use explicit variable names. Try to avoid abbreviating.

Clarity is more important than having short variable names, as most people can use auto-completion anyway. Some abbreviation are okay, such as using `p_` or `p` or anything of the like before a pointer, or `physics` as `phx`. Generally speaking, abbreviations that are consistents among the codebase are okay. If you really want to abbreviate something, try to do so by removing all vowels, for example: `inputHandler` can become `inpHdl`.

Avoid obscure abbreviations such as `u_m` instead of `universe_master` for example, or naming a bunch of integer parameters `a, b, c, d` instead of what they are.

## Include order

Try to order includes in the following fashion:
1. `std` include
2. Library includes, such as `#include <SFML/xxx.hpp>`
3. Wiresmash-related includes. Group them by module/folder. 

## Pointers
`*` goes next to the **type of the variable**, not the name.
```cpp
int *a; // bad
int* b; // good
```

## Naming

### Files, Macros, Constants

Use `lower_snake_case` for **files**, `UPPER_SNAKE_CASE` for **macros, constants, and enum litterals**.  
File extensions are `.h` for header files, `.tpp` for template implementations, `.cpp` for source files.
```cpp
# sourceCode.cpp              // bad
# source_code.cpp             // good

#define usefull_macro {...}   // bad
#define USEFULL_MACRO {...}   // good
```

### CamelCase

For everything else but `class`, use lowerCamelCase. `class` (and by extension `enum` and `struct`) should use UpperCamelCase.  
For `typedef` of templates, use the same as the template parameter.
```cpp
struct myStruct{ int a; } typedef MyStruct;

class MyClass{
public:
    int attributeOfMyClass;
    void myMethod();
}

typedef std::list<int> intList;
typedef std::list<MyClass> MyClassList;
```

## Header guards

Header guards should contain the full path of the file, starting from the include folder. For example, the include guard for the file `./include/foo/foo.h` shoud be:
```cpp
#ifndef FOO_FOO_H
#define FOO_FOO_H

/* Code goes here */

#endif
```

# CMake instructions

## Subdirectories 

Each `CMakeLists.txt`file should only link file in the same folder. To add a subdirectory, use the `add_subdirectory(folder)` command. This is to avoid unnecessarily long file, keep build structure understandable, and ensure future proofing.

## Include directories

For now, everything inside of the `include` folder is an include file/directory. If this change, this will require a **major** version bump, as this may break retrocompatibility.

# Documentation

## Doxygen

More info to come. Documentation is doxygen - style (look at examples in the codebase to know more).

## The author tag

To keep track of code ownership, and maybe ask help / for guidance from previous contributers, it is encouraged to use the authoring tag `@author`. General guidelines:
* When creating a new file / submodules, feel free to only set yourself as the author of the entire file. If you are editing a function, or adding some sort of functionnality to the code, you can just set yourself as the/one of the author of the said function/class/method/etc... 