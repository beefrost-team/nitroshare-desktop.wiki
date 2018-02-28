NitroShare can be built on OS X 10.8+/macOS.

1. Download and install the following tools:

    - [Xcode](https://itunes.apple.com/ca/app/xcode/id497799835?mt=12)
    - [CMake](https://cmake.org/download/)
    - [Qt Online Installer for Mac](http://www.qt.io/download-open-source/)

2. Ensure that the `bin` directory for CMake and Qt have been added to `/etc/paths`.

3. Open the terminal app, change to the root source directory, and build the project:

        mkdir build && cd build
        cmake ..
        make

4. The NitroShare bundle will be in the `out/` directory and can be run with:

        open out/nitroshare.app

### Building a DMG

Run the following command to build a compressed disk image:

    make dmg