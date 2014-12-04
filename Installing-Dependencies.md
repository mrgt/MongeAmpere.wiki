## Installating dependencies on a recent Debian/Ubuntu

``` sh
sudo apt-get install cmake-curses-gui libeigen3-dev cimg-dev libsuitesparse-dev libboost-all-dev libcgal-dev
```

## Installing dependences via homebrew
For MacOs X, older Linux versions or systems where you are not root you can install the missing dependences localy via homebrew/linuxbrew, which provides up-to-date versions of the libraries used by MongeAmpere. The webpages of [homebrew](http://brew.sh/) and [linuxbrew](https://github.com/Homebrew/linuxbrew) provide more information and installation instructions.

NB: If the compiler is too old (Gcc < 4.8), you need to use the homebrew compiler chain instead of the one installed on your machine. Check the instructions on the [Standalone-Installation](https://github.com/Homebrew/linuxbrew/wiki/Standalone-Installation) website.
