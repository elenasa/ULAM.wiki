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

| Leading | Types | Control | Preprocess | Conditional | Values | Functions |
|:--|:--|:--|:--| :--| :-- | :--|
|constant| Atom | break | load | as | false | aref|
|element| Bits | continue | ulam | has | maxof | aset|
|typedef| Bool | else | use | is | minof | behave |
|quark| Int | _goto_ |||self| native |
|union| _Nav_ | if |||sizeof| toInt |
|| Unsigned | return |||true||
|| Unary | while |||||
|| Void |||||


##### Constants

There are several kinds of constants. Each has a data type.
