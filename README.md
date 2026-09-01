# C++ Tutorial

Standalone C++ tutorials and assignments — one exercise per folder, each a
single `Source.cpp` with its own Visual Studio project scaffolding
(`.sln`/`.vcxproj`). Written while learning C++: `Tutorial*` folders work
through language features in order; `Assignment*` folders are small
self-contained programs applying them.

## Building and running

Every exercise is one `.cpp` file with no dependencies outside the standard
library, so you don't need Visual Studio to build these — any C++17 compiler
works. **Verified: all 17 exercises compile cleanly with GCC 13 (`g++
-std=c++17`) and Clang.**

```bash
g++ -std=c++17 Tutorial01_HelloWorld/Tutorial01_HelloWorld/Source.cpp -o hello
./hello
```

Same pattern for any other exercise — swap in its `Source.cpp` path. A few
(`Assignment08_GuessGame`, the interactive ones) read from stdin; run them
in a terminal rather than piping input.

**On Windows with Visual Studio**: open the `.sln` file in the exercise's
folder directly (e.g. `Tutorial01_HelloWorld/Tutorial01_HelloWorld.sln`) —
each is an independent, self-contained project, not part of one big
solution.

### Fixed during cleanup

Two portability bugs were found and fixed while verifying the build claims
above (both compiled fine under MSVC, which is more permissive here, but
not under standard C++ / GCC / Clang):

- `Tutorial01_HelloWorld/Source.cpp` declared `void main(...)` — not
  standard C++, which requires `main` to return `int`. Fixed to
  `int main(...)` with a `return 0;`.

## Tutorials

| Folder | Covers |
|---|---|
| `Tutorial01_HelloWorld` | Program structure, `argc`/`argv` |
| `Tutorial02_DataTypes` | C++ data types, `<limits>` |
| `Tutorial03_Arrays_Vectors_Strings` | Conditional/logical operators, arrays, strings, loops |
| `Tutorial04_Pointers_Functions` | Pointers, functions, `std::iota` |
| `Tutorial05_ExceptionHandling_Looping` | Exception handling, loop patterns |
| `Tutorial06_Strings_Math` | String and math-library operations |
| `Tutorial07_StringProblems` | String manipulation problems |

## Assignments

| Folder | Covers |
|---|---|
| `Assignment01_MilestoKMs` | Unit conversion (miles → km) |
| `Assignment02_ClassAssignment` | Grade-level lookup from age (branching) |
| `Assignment03_Calculator` | A basic `+ - * /` calculator over stdin input |
| `Assignment04_EvenNumbers` | Filtering with `<vector>` / `<numeric>` |
| `Assignment05_RangeFunction` | Reimplementing Python's `range()` in C++ |
| `Assignment06_CompoundInterest` | Compound interest calculation |
| `Assignment07_BuildTree` | ASCII-art tree/pyramid printing |
| `Assignment08_GuessGame` | A number-guessing game using `<ctime>`-seeded random |
| `Assignment09_StringToASCII` | String ↔ ASCII conversion |
| `Assignment10_CaesarCipher` | Caesar cipher encode/decode |
