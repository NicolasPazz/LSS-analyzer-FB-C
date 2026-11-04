# C Language Analyzer (Flex, Bison, C)

Coursework for Syntax and Semantics of Languages at UTN FRBA (2024), built by a team of students. Four assignments that end in a lexical, syntactic and semantic analyzer for a subset of C.

| Folder | Assignment |
| --- | --- |
| `TP1` | Deterministic finite automaton in C that classifies integer constants (decimal, octal, hexadecimal) from a comma-separated input. |
| `TP2` | Flex scanner that recognizes C lexical categories: identifiers, literals, keywords, constants, operators and unrecognized strings. |
| `TP3` | Flex + Bison parser that lists declared variables and functions, statements with their line and column, and syntax errors. |
| `TP4` | Final project: the TP3 parser plus a symbol table and semantic checks (undeclared functions, redeclarations, type conflicts, invalid operands). |

## Build and run

Requires Linux, `gcc`, `make`, `flex` and `bison`.

```bash
cd TP4
make all
./bin/tp4 archivo.i
```

TP1 takes an input and an output file (`./bin/tp1 entrada.txt salida.txt`); TP2, TP3 and TP4 take a preprocessed C file (`.i`).

## Tests

Each assignment has test inputs and expected outputs in `tests/`. The scripts compare the program output with the expected one and require at least 75% of matching lines:

```bash
make -C TP1
./TP1/tests/run_tests_tp_1.sh
```

GitHub Actions runs the tests, a compilation check, `clang-format` and `cppcheck` on every pull request to `main`.
