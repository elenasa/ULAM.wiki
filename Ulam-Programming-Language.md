## Appendix A: Ulam Reference Manual

### Introduction

This manual describes the **ulam** language following the broad outline of the proposed C language standard submitted 31 October 1988. Whenever possible, it will address the same points of interest.

### Lexical Conventions

A program consists of one or more files with the `.ulam` suffix. It is translated in several phases, the low-level lexical transformation carrys out specific _ulam_ directives: `ulam`, `use`, and `load`, and reduces the program to a sequence of tokens.


