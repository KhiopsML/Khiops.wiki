# Khiops C++ Guidelines

1. [Preface](#preface)
2. [Coding Style](#style)

## Preface
These rules describe the general development rules of Khiops. They are mostly *interdictums*.

## Coding Style
Khiops code is written in an Hungarian-ish coding style.

### Variable Name Prefixes
#### **Do** follow the following prefix conventions for variable names of simple types/classes

Common prefixes:
  * `n` for `int` type
  * `l` for `long` type and `LongObject` class
  * `b` for `boolean` type
  * `d` for `double` type and `DoubleObject` class
  * `f` for `float` type and `FloatObject` class
  * `i` for `IntObject` class
  * `o` for `Object` class
  * `s` for `ALString` and `string` types and `char*` class
  * `li` for `LoadIndex` class
  * `cv` for `CharVector` class
  * `sv` for `StringVector` class
  * `iv` for `IntVector` class
  * `lv` for `LongVector` class
  * `dv` for `DoubleVector` class
  * `ov` for `ObjectVector` class
  * `od` for `ObjectDictionary` class
  * `liv` for `LoadIndexVector` class
  * `nkd` for `NumericKeyDictionary` class

#### Exceptions
You can name `int` and `long` with single letter names such as `i`, `j` and `k` when they are indices.

### Method and Function Names
**Do** start method and function names with upper case letters

Bad: `someObject->getLength()`

Good: `someObject->GetLength()`

### Indentation Character
Use tabs to indent blocks (the default of Visual Studio).

CodeMaid helps a lot with this point.

### Braces
**Do** use the *Allman* style for braces in blocks of code:
  * The opening brace must be placed in the next line and at the same indentation level of the previous line
  * The closing brace is at the same indentation level of the opening brace
  * Code inside the block goes at the next level of indentation.

Example:
```c++
while (x == y)
{
    something();
    somethingElse();
}
```

### Line length
100 chars is preferable. Lines can be longer if they are more readable but the hard limit is 120
characters.

## Programming Constraints

### Method Overloading
**Do not** use method overloading.

Bad:
```
void MyString::Append(string sTail);

void MyString::Append(char cTail);
```

Good:
```
void MyString::Append(string sTail);

void MyString::AppendChar(char cTail);
```


### Pointers & References
Basic types (`int`, `longint`, `double`, `boolean`) are handled without pointers.

Complex classes are handled with pointers. **DO NOT** use C++ references.

####Exceptions

The `ALString` class which is handled as follows:

  * They are declared without pointers
  * As function parameters they are passed as C++ references
  * As functions return values:
    * Use `const ALString&` if the called object have its memory responsibility (ex: accessors)
    * Use `const ALString` if the callee object have its memory responsibility (eg. Creator
      pattern)

The `KWSymbol` class also may use references.


### Method Inlining
**DO** use `inline` in methods that a-priori can be called often (e.g: accessors are good candidates).

When in doubt **DO NOT** inline.

### Member Access
**DO** declare all class member object/variables as `protected`.
- For class parameters **DO** implement both `Get` and `Set` accessors.
- Internal and work objects may implement a `Get` accessor.

Within the class or subclasses **DO** prefer accesors to interact with class members instead of
doing it directly.

### Assertions
The `Norm` base library provides three macros to implement the "programming by contract" paradigm:
`assert`, `require` and `ensure`. Additionally, a `check` macro is available to assert that
a pointer is not `NULL`.

## Code Structure

### Variable declaration
Follow the "old" C declaration style: In a method or function **DO** place all variable
declarations at the beginning:
```
void MyClass::DoSomething()
{
    int i;
    ALString sSomeWord;
    ObjectDictionary* myDict;

    // Rest of the code
}
```

### Header files
Header files **must contain**
  * The forward declaration of all the classes implemented in the corresponding `.cpp` file
  * All the necessary `#include` statements for the declared classes
  * The code of all inlined methods and functions

Always put the `#pragma once` statement at the beginning of a header file.

The order of the code in the file is as follows
```
#pragma once

// class declarations

// includes

// class prototype definitions

// inline methods
```

## Comments and Documentation
In the header comment every coherent block of functions related between them (e.g. getters and
setters usually are commented as a block).

Classes must have a comment describing its functions and services

**Do** comment your code as if it were a document: A comment for each paragraph of code. A paragraph
can be short if the method called is complex.


## C++ Features and Popular Libraries
The C++ subset that Khiops uses is very minimal and most common C++ features and libraries **are not
allowed**. All the basic and utility classes are implemented in the `Norm` library.

### C++ std library
Not allowed in most cases. Exceptions:
- `string` class
  - However **prefer** `Norm`'s string class `ALString` to `string` and `char*`.
- `fstream` classes and its related `cout` and `cin` built-in streams.

### C API
Allowed for low level code.

### C++ Templates
**DO NOT** use.

### C++ Exceptions
**DO NOT** use.

### Boost
**DO NOT** use.
