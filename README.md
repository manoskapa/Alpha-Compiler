# Alpha Compiler

A complete compiler and virtual machine for **Alpha**, a small dynamically typed scripting language, written in C with Flex and Bison.

The compiler takes an Alpha source file through lexing, parsing and semantic checks, generates intermediate code (quads), translates it into instructions for the Alpha Virtual Machine (AVM) and writes them to a binary bytecode file. The VM then loads that file and executes it.

Team project for the Compilers course at the Department of Computer Science, University of Crete.

## Pipeline

| Phase | File | What it does |
|---|---|---|
| 1. Lexical analysis | `phase1.l` | Flex scanner for identifiers, literals, keywords, operators and punctuation |
| 2. Syntax and semantic analysis | `phase2.y`, `SymTable.c` | Bison grammar of Alpha, symbol table with scopes, checks for invalid function and variable use |
| 3. Intermediate code | `phase3_1.c` | Translates the parsed program into quads |
| 4. Target code | `phase4.c` | Turns quads into AVM instructions, builds the constant pools (numbers, strings, library and user functions), patches incomplete jumps and writes the bytecode file |
| 5. Virtual machine | `phase5.c` | Loads the bytecode, initialises the runtime stack and executes the instructions |

## Build

Requires `gcc`, `flex` and `bison` (Linux or WSL).

```sh
make
```

This produces two executables: `phase4` (the compiler) and `phase5` (the VM).

## Run

```sh
./phase4 test_xrap.asc   # compile: prints the quads and instructions, writes filename.abc
./phase5                 # execute filename.abc
```

`test_xrap.asc` is a sample Alpha program included in the repository. `make clean` removes the generated files.
