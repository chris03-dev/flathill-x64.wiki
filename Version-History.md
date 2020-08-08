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