The entire collection of improvements and code changes since flathill's first release on GitHub.

All source code until `v0.2.1-alpha` are licensed under the BSD 2-Clause Patent license.

All source code since `v0.3.0-alpha` will be under the Universal Permissive License, version 1.0.

## v0.5.0-alpha
### Features
- Added task (AKA build) support for Visual Studio Code (see `.vscode/` Folder)
- Added Workspace and .flat file theme support for Notepad++ (see `.npp/` Folder)
- Build scripts are now located on the new `scr/` folder
- With `linemod.cpp`:
     - Added support for character as numbers
     - Added support for binary numbers (prefix `0b`)
     - Added support for string constants
     - Added support for float numbers

### Improvements
- `flat.cpp`: Array size declaration now supports hex and binary numbers

### Bugfixes
- With `flat.cpp`:
     - Re-included `push rax` to parsing parenthesis in assembly output
     - Assembly format changed from `PE64 GUI` to `PE64 console` so text appears on console (past tests were made with Notepad++)
     - File input argument should now work when using Windows Powershell, with the inclusion of `./` in the beginning of the argument
- Build scripts now create the `bin/` directory (if not already existing) where the binary output should be located

### Notes
- How-to-build flathill tutorial may be changed soon after this release.

## v0.4.0-alpha
Added support for arrays, multiple inline variable declaration, dynamic/static function calls, and explicit dereferencing.
### Features
- `flat.cpp`/`linemod.cpp`: Function call is more explicit (`@func` if using a static call, `$func` if using a dynamic call)
- With `flat.cpp`:
     - Global variable declaration with value definition is now supported
     - Variable array declaration is now supported (e.g. `d16 10 var`, `d32 2 50 var`)
     - Dereference prefix now requires explicit type resizing (`$b`, `$w`, `$d`, `$q`, as in `$w.var` or in cases of recursive dereferencing, `$$w.var`)
     - Multiple inline variable declaration is now supported (e.g. `d32 10 a, b = 20`)

### Improvements
- `linemod.cpp`/`flat.cpp`: stack scope prefix now hidden inside compiler; `lexereq` modified to support this behavior
- With `flat.cpp`: 
     - Stack variables are now easier to access in assembly language (i.e. just use the stack names directly)
     - Stack variables now declared directly below the function for easier readability in assembly output file
     - Moved major variables (file streams, vectors, string streams) to global scope
     - Stack variable declaration uses `equ` instead of `define` in assembly code
     - Inline assembly block now uses code directly after the "lang asm:" header 

### Bugfixes
- With `linemod.cpp`: 
     - `lexereq` function now works with multiplication and division of non-numeric rvalue
     - `lexereq` function now works with prefixed rvalue located at the end of parenthesis
     - `lexereq` function now works with rvalue with reference prefix
     - `isnumeric` function now properly identifies negative numbers with 2+ digits

### Notes
- Pointer types (ptr8, ptr16, ptr32, ptr64) are no longer supported
- Reference equals (@=, $=) are no longer supported

## v0.3.1-alpha
Added inline assembly support, and many improvements and bugfixes.

### Features
- `flat.cpp`: Added inline assembly support through reserved keywords `lang asm:`; nested code is direct input (no tokenization or parsing)
    - If global, assembly will be inserted in the .data section
    - If inside function, assembly will be inserted in the .text section
    - Inline assembly starts with `:`, ends with `;`

### Improvements
- With `flat.cpp`:
    -Improved structure of if statements in source code
    - Changed insertion of `xor rdx, rdx` to `xor edx, edx` only when function is first detected in line
    - Removed insertion of `xor rax, rax` before `lexereq` call in arithmetic parsing
    - `fstr`, `fnstr` are now vectors instead of lists
- With `linemod.h`: 
    - Added new enum `vartype` in source (used to make switch case statements involving types)
    - Added new function `findnoqs` (variation of `findnoq`, used in cases where substrings have multiple instances)
- With `linemod.cpp`: 
    - Insert `xor eax, eax` only when the first token represents a variable, or when using a dereferenced variable
    - `nextword` function no longer identifies colons and semicolons as whitespace; as a result...
    - Improved parsing inside function call
    - String used in `lexereq` now automatically excludes semicolons

### Bugfixes
- `flat.cpp`: function call without lvalue empty parameters now works
- With `linemod.cpp`: 
    - `nextword` function now stops when index n reaches the size of the string
    - `isnumeric` function now correctly identifies non-hex/binary numbers with more than 2 digits
    - `isnumeric` function now correctly identifies numbers with negative values
    - rvalue no longer rejects argument values of a function
    - lvalue `rax` register is no longer overwritten by rvalue `rax` register when using rvalue parenthesized equations
    - lvalue `rax` register is reset to 0 when `lexereq` performs a recursion
    - `mul` and `div` operations now uses `rbx` registers to avoid logical errors
    - `reg_ax` register no longer has empty values for pointer types

## v0.3.0-alpha
Added support for functions, parameters, return value, pointer types, referencing, dereferencing, and bitwise operators.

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