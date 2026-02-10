Alpha Compiler – Phases 1–5

This project implements a compiler for the Alpha programming language, developed across 5 phases.
The compiler implements: lexing and parsing, semantic analysis with symbol-table/scope management,quad-based intermediate code generation, translation to AVM instructions and bytecode (.abc), and an AVM runtime that loads 
and executes the produced bytecode.

The project is implemented in C, using Flex and Bison, and is built with Makefile.

Phase 1 – Lexical Analysis Implemented(phase1.l)with Flex Recognizes identifiers,literals,keywords,operators,and symbols .Generates phase1.c during compilation

Phase 2 – Syntax Analysis(phase2.y)Uses Bison ,Defines grammar of the Alpha language

Phase 3 – the compiler translates the parsed program into an intermediate representation using quads

Phase 4 – the compiler takes the intermediate quads produced in Phase 3 and translates them into Virtual Machine instructions.
This stage builds the final low-level instruction stream, manages constant/function pools (numbers, strings, libfuncs, userfuncs),resolves jumps with incomplete-jump patching, and can export the produced code into a binary bytecode file (.abc) for execution by the VM.

Phase 5 - implements the Alpha Virtual Machine (AVM) that reads and runs the compiled bytecode file (.abc) generated in Phase 4.Loads bytecode from filename.abc,Initializes runtime,Executes instructions.


