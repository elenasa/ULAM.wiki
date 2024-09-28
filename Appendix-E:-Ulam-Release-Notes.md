## Change Summary

In addition to RESOLVED issues and _pesky bug fixes_, here are the major enhancements to the _ulam_ compiler since 2015, by version:

#### _ulam_, v 6.0 
develop branch

* 18-bit consecutive user String indexes (String.sizeof)
* C++ generated GetDataMembersSize() for elements also
* New 'positionof' operator: data members, baseclasses
* Reference casts in return statements
* Recursive template typedef fixes (20230311)
* Allow local var w same name as a function called (20230320)
* New keyword '@Concrete' to test classes for abstract errors (20230508)
* Mangled name of a zero length array indicated by `n11`, for primitives now, as well as classes (20240610)  
* Extra runtime check of calculated relative position, e.g. used by refs and casts (20240620)
* Preprocessing directives (load/use) on files that contain locals filescope defs (20240822)
* Insure DM are initialized with constants only, even same name; look for first one in hierarchy (20240928)

#### _ulam_, v 5.0.7 
6/6/2022

* Multiple inheritance
* Shared base classes
* Union inheritance (like quarks)
* Casting Bits and classes
* 20-bit consecutive user String indexes (String.sizeof)
* Cast String to Bool to validate
* Member constants and typedefs in Class Parameter types and default values
* Constant atoms and constant atom arrays
* `constantof` default class value as a constant (unlike `instanceof`)
* Typedef Search Priority: class hierarchy, locals filescope, global scope
* Big Bits support, up to 8K bits: <<, >>, ==, !=, |, &, ^
* One's Complement (~), and overload
* 0 to 64-bit quarks and unions.

***

#### _ulam_, v 4 
11/28/2018

* C-99 struct initialization for classes
* Named `constant` classes
* `constant` function parameter: won't be changed
* Global String pool
* Compile-time assignment of Class Registry IDs
* Compile-time assignment of MFM Element Types

***

#### _ulam_, v 3 
11/28/2017

* Strings: constant, 32-bit
* Functions: may return a reference (`&`)
* Class Constructors: `Self(T,)`
* Custom Arrays: `aref` returns a reference (`aset` deprecated)
* Overloaded operators
* `local` filescope constants and typedefs
* `lengthof` operator: number of items in array, characters in a String
* Ternary operator (`?:`)
* `@Override` insures implementation of a virtual function (like Java)
* Switch-like statement: `which`
* Double-quoted filename to `load` non-ulam files

***

#### _ulam_, v 2 
7/31/2016

* Single inheritance
* `UrSelf`, the primal base class
* Virtual functions
* `Self`,`self`,`Super`,`super` keywords
* Elements: atom-based, atom-size
* Transients: 8Kb max size
* Array, initialization


***

#### _ulam_, v 1 
8/5/2015

* Initial Release: Elements, Quarks, and Unions
