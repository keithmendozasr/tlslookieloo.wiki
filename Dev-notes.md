## Dev environment
Project was first developed on Debian 10.


## Running valgrind
Use --leak-check=full --undef-value-errors=no. --leak-check=full for obvious reasons. --undef-value-errors=no is to keep a ton of OpenSSL-related issues from flooding our output burying actual issues.

## Running clang-tidy
Use the following options to run clang-tidy
```
-checks=-\*,cppcoreguidelines-\*,-cppcoreguidelines-pro-bounds-pointer-arithmetic -header-filter=./tlslookieloo/include/*
```