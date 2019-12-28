# Building for Mac OS

Below are instructions to build on macOS. Please see the component list for version used

## Build tools
*  CMake 3.15.2
*  Apple clang version 11.0.0

## Components installed via Homebrew
*  argp-standalone
*  openssl@101
*  pkg-config
*  yaml-cpp
*  robot-framework (to run functional test scripts)


## Installation steps
1. Install the build tools and dependency components listed above
1. Create a build directory and cd to it
1. Run the following to build tlslookieloo:
   ```
   export PKG_CONFIG_PATH=$(brew --prefix openssl)/lib/pkgconfig
   cmake -DCMAKE_EXE_LINKER_FLAGS:STRING="-L$(brew --prefix openssl)/lib -L$(brew --prefix argp-standalone)/lib -largp" ~/rv6_mount/tlslookieloo
   cmake --build .
   ```
1. The executable will be in src/tlslookieloo

## Running the tests
Running the functional tests requires either the firewall to be disabled, or tlslookieloo to be allowed to accept all incoming connections. It also requires that the Homebrew-installed openssl be the one found during executable search.