# Dev Notes

## Dev environment
Project was first developed on Debian 10.

## Running valgrind
Use --leak-check=full --undef-value-errors=no. --leak-check=full for obvious reasons. --undef-value-errors=no is to keep a ton of OpenSSL-related issues from flooding our output burying actual issues.

## Running clang-tidy
Use the following options to run clang-tidy
```
-checks=-\*,cppcoreguidelines-\*,-cppcoreguidelines-pro-bounds-pointer-arithmetic,-cppcoreguidelines-avoid-goto -header-filter=./tlslookieloo/include/*
```

## Signing commits
In all honesty, this tool can be used to compromise the integrity of communication between a server and client. In order to maintain the integrity of the code commit signing is required.

All contributors is expected to sign their commits. See [7.4 Git Tools - Signing Your Work](https://git-scm.com/book/ms/v2/Git-Tools-Signing-Your-Work) for setting up your dev environment to sign your commits. 

See [Telling Git about your signing key](https://help.github.com/en/articles/telling-git-about-your-signing-key) to add your signing key to your GitHub account. That way, when your pull request is reviewed GitHub will display that your commit's signature is verified to have been done by you.