### Appendix A: Ulam Reference Manual

#### Introduction

This manual describes the **ulam** language adhering closely to the broad outline of the proposed C language standard submitted 31 October 1988. Whenever possible, it addresses the same points of interest.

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
  - _functions_ returning objects of a given type; declared as class (or structure) members only;
  - _element_ a class containing a sequence of objects of various types;
  - _quark_ a structure containing a sequence of objects of various types;
  - _unions_ a quark capable of containing any one of several objects of various types.

##### Type Qualifiers

_ulam_ has two qualifiers that reduce the space requirements of an object:

An **element parameter**, indicated by the keyword `element` preceding a declared element object is similar to the `static` keyword in C; and has a zero cost in space to the element it belongs.

The **constant** keyword preceding a declared object with a value, announces its value will not be changed and occupies no space in the class or structure it belongs.

Class parameters, like `template parameters` in C, are treated as constants (no keyword needed); their values are specified per instance and maybe influence the overall size of their object.

#### Objects and Lvalues

An _object_ is a named region of storage (?); an _lvalue_ is an expression referring to an object. The name "lvalue" originates from the assignment expression `y = x` where the left operand y must be an lvalue expression. Each operator specifies whether it expects lvalue operands and whether it yields an lvalue. 

#### Conversions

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


####Expressions

The grammar in Section XXXX incorporates the precedence and associativity of the operators.

#####Primary Expressions

Primary expressions are identifiers, constants, or expressions in parentheses. Strings are not currently supported in _ulam_. Its type is specified by its declaration. 

#####Postfix Expressions

The operators in postfix expressions group left to right. They currently include: array references, function calls, and selected members of an element or quark.

######Array References

An lval expression in square brackets is a postfix expression denoting a subscripted array reference.

`<IDENT> + '[' + <EXPRESSION> + ']'`

######Function Calls

A function call is a postfix expression: a function designator/name followed by parentheses containing a possibly empty or comma-separated list of assignment expressions which constitute the ordered arguments to the function. 

`<FUNC_CALL> := <IDENT> + '(' + <ARGS> + ')'`

`<ARGS> := 0 | <ARG> | <ARG> + ',' + <ARGS>`

`<ARG>  := <ASSIGN_EXPRESSION>`

The term _argument_ is used for an expression passed by a function call; the term _parameter_ is used for an input object received by a function definition, or as described in a function declaration.

All argument passing is strictly by value. A function may change the values of its parameters objects, but these changes do not affect the values of the arguments. The first two arguments are automatically passed as reference: the _ulam_ context, and the `self` object.

The number of arguments must be the same in type and number of the explicitly described parameters, unless the declaration's parameter list ends with the ellipsis notation (, ...). In that case, the number of arguments must equal or exceed the number of parameters. 

The order of evaluation of arguments is unspecified, however, the arguments and the function designator are completely evaluated, including all side effects, before the function is entered. Recursive calls to any function are permitted.
 
######Member Select Expression

A postfix expression followed by a dot followed by an identifier is a postfix expression. The first operand expression must reference an element or quark, and the identifier must name a member of the element or quark. The value is the named member of the element or quark, and its type is the type of the member.

`<MEMBER_SELECT_EXPRESSION> := <IDENT_EXPRESSION> + '.' + ( <IDENT_EXPRESSION> | <OF_CONSTANT> )`

######Postfix Incrementation

Postfix incrementation/decrementation is unsupported at this time.

#####Unary Operators

Expressions with unary operators group right-to-left.

`<UNOP> := '-' | '+' | '!' | <CAST>`

######Prefix Incrementation

A unary expression preceded by a ++ or -- operator is a unary expression. The operand is incremented (++) or decremented (--) by 1. The value of the expression is the value after the incrementation (decrementation). 
The operand must be an lvalue; the result is not an lvalue.

######Unary Plus Operator
The operand of the unary + operator must have an arithmetic type, and the result is the value of the operand.

######Unary Minus Operator
The operand of the unary - operator must have an arithmetic type, and the result is the negative of its operand.

######One's Complement Operator
Is not currently supported at this time.

######Logical Negation Operator

The operand of the ! operator must have arithmetic type, and the result is 1 if the value of its operand compares equal to 0, and 0 otherwise. The type of the result is Int.

#####Casts

A unary expression preceded by the parenthesized name of a type causes conversion of the value of the expression to the named type. This construction is call a _cast_.  An expression with a cast is not an lvalue.

#####Of Operators

The _sizeof_ operator yields the number of bits required to store an object of the type of its operand. The operand is either an expression, which is not evaluated, or a type name. When sizeof is applied to an array, the result is the total number of bits in the array, that is, the number of elements  times the size of one element. When applied to a class, structure, or union, the result is the number of bits in the object. The operator may not be applied to an operand of a function type. The result is an Unsigned integral constant.

The _minof_ operator yields the least possible value of the type of its operand. The operand is either an identifier, or a type name. The operator may not be applied to an operand of a function type, class, structure or array. The result is the type of the operand.

The _maxof_ operator yields the greatest possible value of the type of its operand. The operand is either an identifier, or a type name. The operator may not be applied to an operand of a function type, class, structure or array. The result is the type of the operand.


#####Multiplicative Operators

The multiplicative operators group from left-to-right.  The operands of * and / must have arithmetic type; the operands of % must have integral type. The usual arithmetic conversions are performed on the operands, and predict the type of the result.

`<MULOP> := '*' | '/' | '%'`

#####Additive Operators

The additive operators group from left-to-right. 

`<ADDOP> := '+' | '-'`

#####Shift Operators

The shift operators group from left-to-right. Each operand must be integral, and is subject to integral promotion.

`<SHIFTOP> := '<<' | '>>'`

In _ulam_, the bit-size of the type influences the result of a shift operation due to dropped bit positions; arithmetic and multiplicative operations saturate their results rather than dropping bits.

#####Relational Operators

The relational operators group left-to-right.

`<COMPOP> := '<' | '>' | '<=' | '>='`

The result is 0 if the specified relation is false and 1 if it is true. The type of the result is Bool (1-bit).

#####Equality Operators

`<EQOP> := '==' | '!='`

The equality operators follow the same rules as the relational operators except for their lower precedence. (Thus a < b == c<d is 1 whenever a<b and c<d have the same truth-value.)

#####Bitwise Operators

Bitwise operators apply only to integral operands.

`<BITOP> := '&' | '|' | '^'`

#####Logical Operators

Logical operators group left-to-right. The result is Bool.

`<LOGICALOP> := '&&' | '||'`

Logical AND operator guarantees left-to-right evaluation: the first operand is evaluated including all of its side-effects; if it is true, the right operand is evaluated.  The expression's value is true iff both operands are true. The result is Bool.

Logical OR operator guarantees left-to-right evaluation: the first operand is evaluated, including all side-effects, and if the value is 0, the expression takes the value of the second operand; otherwise the expression takes the value of the first operand without evaluating the second.

#####Conditional Operator

Not currently supported at this time.

####Assignment Expressions
All assignment expressions group left-to-right.

`<ASSIGN_OP> := '=' | '+=' | '-=' | '*=' | '&=' | '|=' | '^='`

An expression of the form E1 op = E2 is equivalent to E1 = E1 op (E2) except that E1 is evaluated only once.



