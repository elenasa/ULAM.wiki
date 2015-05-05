### Appendix A: Ulam Reference Manual

#### Introduction

This manual describes the **ulam** language following the broad outline of the proposed C language standard submitted 31 October 1988. Whenever possible, it addresses the same points of interest.

#### Lexical Conventions

A program consists of one or more files with the `.ulam` suffix. It is translated in several phases. The low-level lexical transformation carries out specific _ulam_ directives: `ulam`, `use`, and `load`, and reduces the program to a sequence of tokens.

##### Tokens

There are 6 classes of token: single, has data, keyword, error, comment, and unclear. White space (blanks, tabs, newlines, formfeeds, and comments) is ignored except to separate tokens. There is a single token look ahead and unread, where the next token is the longest string of characters that could constitute a token.

##### Comments

Two types of comments are supported: traditional C style comments that begin with `/*` and end with `*/` and may span multiple lines; C++ style comments begin with `//` and end a line. Comments do not nest.

##### Identifiers

 An _identifier_ is a sequence of letters and digits where the first character must be a letter.
Underscores are treated as a letter after the first character. Upper and lower case letters are different. _ulam_ extends this difference, such that, identifiers that begin with an upper case letter are types, and lower case letters are names of variables, constants, methods, and class instances. Strings are not supported at this time.

##### Keywords

The following identifiers are reserved for use as keywords and may not be used otherwise:

| Derived Types | Primitive Types | Control | Pre-process | Conditional | Values | 
|:--|:--|:--|:--| :--| :-- |
|constant| Atom | break | load | as | false |
|element| Bits | continue | ulam | has | maxof | 
|typedef| Bool | else | use | is | minof |
|quark| Int | for |||self|
|union| Unsigned | _goto_ |||sizeof| 
|| Unary | if |||true|
|native| Void | return ||||
||  |while|||

Note: Table entries italicized are for internal use only.

##### Constants

A subset of the C constants that _ulam_ supports include: integer and boolean. 

An integer constant may be suffixed by the letter `u` or `U` to indicate that it is unsigned. Hexidecimal integers are preceded by `0x` or `0X` (digit zero); values 10 through 15 are represented by `a` or `A` through `f` or `F`.

Boolean values, `true` and `false` initialize all bits to one and zero, respectively.

Named constants are preceded by the keyword `constant`. 

Special constants: `minof`, `maxof` and `sizeof`, may be used after a type or variable name.

#### Syntax Notation

#### Meaning of Identifiers

Identifiers, or names, refer to a variety of things: functions or methods, classes (elements), structures or unions (quarks); members of elements and quarks; parameters of functions, elements and quarks; typedef alias names, named constants, function call arguments, and objects. An object is also called a variable. 

A name also has _scope_, the region of the program in which it is known, and whether or not the same name in another region refers to the same object or function (linkage).

##### Storage

For indefinite scalability, the only persistent data memory is a spatial grid of **Atom** storage; there is no dedicated heap nor random-access main memory.  There is an implicit stack for function calls during a single event. The underlying MFM tile structure is not directly accessible from _ulam_.

##### Basic Types

There are several fundamental, or primitive, types that can be declared in widths ranging from 1 to 32 bits, with the exception that Bool uses only odd widths.

| Ulam type | Interpretation |
|:--:| :---:|
| `Unary`(_k_) | Base 1 (population count) |
| `Unsigned`(_k_) | Base 2 positional |
| `Int`(_k_) | Two's complement base 2 | 
| `Bool`(_k_) | Boolean (majority of pop. count) |
| `Bits`(_k_) | Uninterpreted bit values |
| `Void` | Empty set of values |

##### Derived Types

Derived types are constructed from the primitive types as follows:
  - _arrays_ of objects of a given type;
  - _functions_ returning objects of a given type; declared as class members only;
  - _structures_ containing a sequence of objects of various types, called `quark`;
  - _unions_ a quark capable of containing any one of several objects of various types.

##### Type Qualifiers

_ulam_ has two qualifiers that reduce the space requirements of an object:

An **element parameter**, indicated by the keyword `element` preceding a declared object, is similar to the `static` keyword in C, and has a zero cost in space to the element class it belongs.

The **constant** keyword preceding a declared object with a value, announces its value will not be changed and occupies no space in the class it belongs.

Class parameters are treated as constants (no keyword needed); their values are specified per instance and maybe influence the overall size of their object.

#### Objects and Lvalues

An _object_ is a named region of storage (?); an _lvalue_ is an expression referring to an object. The name "lvalue" originates from the assignment expression `y = x` where the left operand y must be an lvalue expression. Each operator specifies whether it expects lvalue operands and whether it yields an lvalue. 

#### Conversions
'
/
Many operators cause conversions. The effect is to bring operands into a common type, which is also the type of the result. In C, this pattern is called the _usual arithmetic conversions_. The rules for arithmetic, logical, comparison, and bitwise operations follow. 

#####Arithmetic

Except for 2 Unsigned operands, all arithmetic operations are performed as 32-bit signed integers. If one operand is unsigned, and the other isn't, a warning is given, but signed integer wins. A Class (i.e. quark) along with anything else always goes to Int.

#####Logical

All logical operations are performed as Bool. The bitsize is the left operand size if it is a Bool; otherwise the right operand size if it is a Bool; and, if neither are Bool, the default bitsize is used (currently 1-bit).

#####Comparison

Same as arithmetic rules.

#####Shift

All shift operations are performed as the type of the lefthand side.

#####Bitwise

When both operands of a bitwise operation are the same type, the type is maintained; otherwise they are converted to `Bits`.

Furthermore, in _ulam_, arithmetic operations saturate the bitsize of their type. For example, the result of `3 * 4` , as an Unsigned 3-bit type, is 7 (its maximum value); however, the left logical shift operation `3 << 2` for the same type is 4 as bits drop off.   






 





