# Code conventions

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

## The author tag