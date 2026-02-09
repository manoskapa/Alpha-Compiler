Alpha Compiler – Phases 1–5

This project implements a compiler for the Alpha programming language, developed incrementally across 5 phases.
The compiler supports lexical analysis, syntax analysis, semantic analysis with scope handling and intermediate code generation.
(A separate executable is also provided for Phase 5.)
The project is implemented in C, using Flex and Bison, and is built with Makefile.Input programs through stdin.


Build Instructions
Build all targets:make

This produces two executables:

phase4 compiler up to intermediate code generation
phase5 Phase 5 executable

Phase 1 – Lexical Analysis Implemented(phase1.l)with Flex

Recognizes identifiers,literals,keywords,operators,and symbols
Generates phase1.c during compilation

Phase 2 – Syntax Analysis(phase2.y)Uses Bison ,Defines grammar of the Alpha language
___________________________up to here its ok________________
Phase 3 – Semantic Analysis(phase3_1.c),uses a symbol table (SymTable.c)

Handles:
Scope creation,destruction
Function scopes
Identifier resolution
Prints scope and rule-reduction information for debugging

Phase 4 – Intermediate Code Generation(phase4.c)
Generates intermediate representation for the program
Handles expressions, function calls, and return statements
Executed via the phase4 binary

Phase 5(phase5.c)

Compiled as a separate executable
Intended for later-stage processing and extensions
Running the Compiler

Run Phase 4:
./phase4 < test_xrap.asc
Run Phase 5:
./phase5
