### Appendix A: Ulam Reference Manual

#### Introduction

This manual describes the **ulam** language following the broad outline of the proposed C language standard submitted 31 October 1988. Whenever possible, it addresses the same points of interest.

#### Lexical Conventions

A program consists of one or more files with the `.ulam` suffix. It is translated in several phases. The low-level lexical transformation carrys out specific _ulam_ directives: `ulam`, `use`, and `load`, and reduces the program to a sequence of tokens.

##### Tokens

There are 6 classes of token: single, has data, keyword, error, comment, and unclear. White space (blanks, tabs, newlines, formfeeds, and comments) is ignored except to separate tokens. There is a single token look ahead and unread, where the next token is the longest string of characters that could constitute a token.

##### Comments

Two types of comments are supported: traditional C style comments that begin with `/*` and end with `*/` and may span multiple lines; C++ style comments begin with `//` and end a line. Comments do not nest.

##### Identifiers

 An _identifier_ is a sequence of letters and digits where the first character must be a letter.
Underscores are treated as a letter. Upper and lower case letters are different. _ulam_ extends this difference, such that, identifiers that begin with an upper case letter are types, and lower case letters are names of variables, constants, functions, and classes.

##### Keywords

The following identifiers are reserved for use as keywords and may not be used otherwise:

| Initial | Types | Control | Preprocess | Conditional | Values | Methods |
|:--|:--|:--|:--| :--| :-- | :--|
|constant| Atom | break | load | as | false | aref|
|element| Bits | continue | ulam | has | maxof | aset|
|typedef| Bool | else | use | is | minof | behave |
|quark| Int | _goto_ |||self| native |
|union| _Nav_ | if |||sizeof| test |
|| Unsigned | return |||true|toInt|
|| Unary | while |||||
|| Void |||||

Note: Table entries italicized are for internal use only.

##### Constants

A subset of the C constants that _ulam_ supports include: integer and boolean. 

An integer constant may be suffixed by the letter `u` or `U` to indicate that it is unsigned. Hexidecimal integers are preceeded by `0x` or `0X` (dgiti zero); values 10 through 15 are represented by `a` or `A` through `f` or `F`.

Boolean values, `true` and `false` initialize all bits to one and zero, respectively.

Named constants are preceded by the keyword `constant`.

#### Syntax Notation

#### Meaning of Identifiers

Identifiers, or names, refer to a variety of things: functions, classes (elements), structures or unions (quarks); members of elements and quarks; parameters of functions, elements and quarks; typedef alias names, named constants, function call arguments, and objects. An object is also called a variable. 

A name also has _scope_, the region of the program in which it is known, and whether or not the same name in another region refers to the same object or function (linkage).

#### Storage

For indefinite scalability, the only persistent data memory is a spatial grid of **Atom** storage; there is no dedicated heap or randoim-access main membory.  There is an implicit stack for function calls during a single event. The underlying MFM tile structure is not directly accessible from _ulam_.

#### Basic Types

There are several fundamental, or primitive, types that can be declared in any width from 1 to 32 bits, except Bool uses only odd widths.

| Ulam type | Interpretation |
|:--:| :---:|
| `Unary`(_k_) | Base 1 (population count) |
| `Unsigned`(_k_) | Base 2 positional |
| `Int`(_k_) | Two's complement base 2 | 
| `Bool`(_k_) | Boolean (majority of pop. count) |
| `Bits`(_k_) | Uninterpreted bit values |






