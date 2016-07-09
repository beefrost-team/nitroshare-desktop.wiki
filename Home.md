Welcome to the NitroShare wiki!

This page contains information about how to build NitroShare from source, how the code for NitroShare is organized, and reference material for interacting with the application via its API and through the broadcast and transfer protocols.

### Build Instructions

In order to build NitroShare on any platform, you **must** have the following installed:

- [CMake 3.2.0+](https://cmake.org/download/)
- C++ compiler with support for C++11:
    - [Microsoft Visual C++ 2013+](https://go.microsoft.com/fwlink/?linkid=691978)
    - [GCC 4.7+](https://gcc.gnu.org/releases.html)
    - [Clang 3.1+](http://llvm.org/releases/download.html)
- [Qt 5.1+ (Qt 5.3+ required for building installers)](https://www.qt.io/download/)

If you want to include support for the new local HTTP API, you will also need the following:

- [libQHttpEngine](https://github.com/nitroshare/qhttpengine)

Instructions for building on each supported platform are provided below:

- [[Building on Windows]]
- [[Building on OS X]]
- [[Building on Linux]]

### Reference

- [[Broadcast Protocol]]
- [[Transfer Protocol]]
- [[Local HTTP API]]