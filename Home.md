Welcome to the MongeAmpere wiki!

## Building

Once you have all the dependencies, building should be rather straightforward. Create a out-of-source build folder:

``` sh
cd path/to/MongeAmpere/..
mkdir MongeAmpere-build
cd MongeAmpere-build
```

Configure and build:

``` sh
cmake ../MongeAmpere
```

``` sh
make
```

## Installating dependencies on a recent Debian/Ubuntu

``` sh
sudo apt-get install cmake-curses-gui libeigen3-dev cimg-dev libsuitesparse-dev libboost-all-dev libcgal-dev
```

## Installing dependences via homebrew
For MacOs X, older Linux versions or systems where you are not root, the sources may not be up to date. You can install the missing dependences localy via homebrew/linuxbrew, which provides up-to-date versions of the necessary libraries. To install homebrew/linuxbrew, check their webpage: [homebrew](http://brew.sh/)[linuxbrew](https://github.com/Homebrew/linuxbrew).

``` sh
sudo apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4-openssl-dev libexpat-dev libncurses-dev zlib1g-dev
```

## Installation of homebrew

``` sh
ruby -e "$(wget -O- https://raw.github.com/Homebrew/linuxbrew/go/install)"
```

## Environment variables

Add these lines at the end of your ~/.bashrc, to adapt your environment variables.

``` sh
export PATH="$HOME/.linuxbrew/bin:$PATH"
export MANPATH="$HOME/.linuxbrew/share/man:$MANPATH"
export INFOPATH="$HOME/.linuxbrew/share/info:$INFOPATH"
```

## Errors and updates

Check potential errors and updates with:

``` sh
brew doctor
brew update
```

## Dependences installation

Install the dependences you need:

``` sh
brew install <libraryname>
```

Finally install the program as described higher

# For old systems with gcc < 4.8.1

To use the homebrew compiler chain instead of the old one installed on your machine, check the instructions on the [Standalone-Installation](https://github.com/Homebrew/linuxbrew/wiki/Standalone-Installation) website.
For more information about how to use homebrew and how to correct possible errors, check [homebrew](https://github.com/Homebrew/linuxbrew/) website.