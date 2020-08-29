The entire collection of improvements and code changes since flathill's first release on GitHub.

All source code until `v0.2.1-alpha` are licensed under the BSD 2-Clause Patent license.

All source code since `v0.3.0-alpha` will be under the Universal Permissive License, version 1.0.

## v0.3.1-alpha
Added inline assembly support, and many improvements and bugfixes.

### Features
- flat.cpp: Added inline assembly support through reserved keywords `lang asm:`; nested code is direct input (no tokenization or parsing)
    - If global, assembly will be inserted in the .data section
    - If inside function, assembly will be inserted in the .text section
    - Inline assembly starts with `:`, ends with `;`

### Improvements
- flat.cpp: Improved structure of if statements in source code
- flat.cpp: Changed insertion of `xor rdx, rdx` to `xor edx, edx` only when function is first detected in line
- flat.cpp: Removed insertion of `xor rax, rax` before `lexereq` call in arithmetic parsing
- flat.cpp: `fstr`, `fnstr` are now vectors instead of lists
- linemod.h: added new enum `vartype` in source (used to make switch case statements involving types)
- linemod.h: added new function `findnoqs` (variation of `findnoq`, used in cases where substrings have multiple instances)
- linemod.cpp: Insert `xor eax, eax` only when the first token represents a variable, or when using a dereferenced variable
- linemod.cpp: `nextword` function no longer identifies colons and semicolons as whitespace; as a result...
- linemod.cpp: improved parsing inside function call
- linemod.cpp: string used in `lexereq` now automatically excludes semicolons

### Bugfixes
- linemod.cpp: `nextword` function now stops when index n reaches the size of the string
- linemod.cpp: `isnumeric` function now correctly identifies non-hex/binary numbers with more than 2 digits
- linemod.cpp: `isnumeric` function now correctly identifies numbers with negative values
- linemod.cpp: rvalue no longer rejects argument values of a function
- linemod.cpp: lvalue `rax` register is no longer overwritten by rvalue `rax` register when using rvalue parenthesized equations
- linemod.cpp: lvalue `rax` register is reset to 0 when `lexereq` performs a recursion
- linemod.cpp: `mul` and `div` operations now uses `rbx` registers to avoid logical errors
- linemod.cpp: `reg_ax` register no longer has empty values for pointer types
- flat.cpp: function call without lvalue empty parameters now works

## v0.3.0-alpha
Added support for functions, parameters, return value, pointer types, referencing, dereferencing, bitwise operators

### Features
- `linemod.cpp`/`flat.cpp:` pointer types (i.e. `ptr8`, `ptr16`, `ptr32`, `ptr64`) now supported; use it for storing memory addresses
- `linemod.cpp`/`flat.cpp`: Referencing and dereferencing tokens supported in arithmetic parsing (dereferencing requires pointer typed variable)
- `linemod.cpp`: function call in arithmetic parsing is now supported
- `flat.cpp`: function call without lvalue is also supported
**NOTE: Function calls with more than 4 parameters are NOT RECOMMENDED due to lack of code implementation involving proper use of push-based parameters.**
- `flat.cpp`: Return value of function supported
- `linemod.cpp`: Added bitwise and `&`, or `|`, not `!`, xor `%` operators
- `.desktop`: new file for Linux desktop entry

### Improvements
- `linemod.cpp`: Simplified conditional statements in `lexer`
- `linemod.cpp`: Specified size of assembly arithmetic output in `lexereq`
- `linemod.cpp`: `xor rax, rax` removed from automatic inseration in start of `lexereq`; see below for solution
- `flat.cpp`: `xor rax, rax` inserted in start of arithmetic parsing before `lexereq` call
- `win-compile.bat`: added -Wall to script
- `nix-compile.sh`: added -Wall to script

### Bugfixes
- `linemod.cpp`: `isnumeric` function now correctly identifies hexadecimal and binary numbers

## v0.2.1-alpha
A single command makes a world of difference when it comes to binary sizes. Thank you, `g++ -s`.

### "Minor" improvements:
- Significantly reduced executable sizes due to the use of `-s`.
    - Windows: 136 KB --> 65 KB
    - Linux: 52 KB --> 43 KB

## v0.2.0-alpha
### Features
- `linemod.cpp`:  Added parentheses support for arithmetic parsing in `lexereq`
    - Use in assembly:
        - In lvalue: Store result in `ax` register, before recursion
        - In rvalue: Push `ax` register and store result in `bx` register, before recursion
    - Uses `rax` and `rbx` registers after end of recursion in such scenarios, without exception

### Minor improvements
- In `flat.cpp`:
    - Removed automatic insertion of `section '.data'`/`segment writeable`, and global variables in the Windows binary (the insertion was a temporary fix to an error about `section '.data' ...` requiring such variables in assembly targeting PE64; Now, `section '.data'`/`segment writeable` is only inserted when global variables exist)
    - Arithmetic parsing now requires function scope
    - Repurposed scopelv as counter that determines if scope is global or stack
    - Placed source code for reserved keyword where it should have been
- In `linemod.cpp`:
    - Replaced extended single-line comment to multi-line comment to prevent warning upon build
    - Optimized lvalue and rvalue operations in arithmetic parsing
    - Added `const` and `&` (i.e. no-copy) optimization for compilerdata parameter in `lexereq` function
- In scripts:
    - Changed name of compile scripts (i.e. `compile-nix.sh` --> `nix-compile.sh`, `compile-win.bat` --> `win-compile.bat`)
    - `nix-compile.sh`: Changed newline from `CR LF` to `LF`, so the script now works on bash (tested on WSL Debian)
    - `win-compile.bat`: Turned off echo, and removed `flat.exe` run command for `win-compile.bat`
    - `nix-compile.sh`: Binary now outputs with `.elf` extension

### Bug fixes
- `flat.cpp`: Global variables are no longer assigned as bytes regardless of variable size declaration
- `linemod.cpp`: `reg_ax` variable no longer assigns bx registers when first token (in a multi-token equation) is a number in arithmetic parsing

## v0.1.2-alpha
This is one of the 2 initial binary releases for "flathill", despite the patch numbers indicating otherwise.
### Features
- Added function `findnoq(string, char/string)`
    - Finds substring outside quotes
    - Safeguard against misparsing, thus useful for finding tokens
    - Replaces `string.find(const char*)`, whenever necessary (taking into consideration performance overhead)
- Added global variable quotechar
    - Stores quote character in case of calling findnoq
    - Used as `global` and `extern` variable for all string-based functions to utilize

### Minor improvements
- Modified the compile batch script
- Added and revised some comments

## v0.1.1-alpha
This is one of the 2 initial binary releases for "flathill", despite the patch numbers indicating otherwise.
### Minor improvements
- In function `lexereq(stringstream, compilerdata, string, string)`:
- Optimized first operation (i.e. use of lvalue in case of more than one token)
- Token lvalues now support ax register initialization if such token is a variable

### Bug fixes
- In function `isnumeric(string)`: Variables with character length of 3+ are no longer misidentified as numbers

## v0.1.0-alpha
This is the first (supposed-to-be) version that is missing due to repository mismanagement. Don't ask how, because if you did, you likely just didn't read the whole thing, did you?