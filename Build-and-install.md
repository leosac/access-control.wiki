# This document is extremely outdated.


## Build from source

You will need a working Linux environment and the following packages:
* GCC 4.8+ (any C++11-compatible compiler should do)
* Git (to clone the repo)
* CMake 2.8.8 (and above)
* Boost 1.41 (and above)
* TCLAP
* GoogleTest is required if you plan to build the test suite.

```shell
sudo apt-get install g++-4.8 git cmake libboost-all-dev libtclap-dev
```

**Note:** Make sure `g++ --version` shows at least 4.8. You can use the `update-alternative` command on Debian to set the default version of `gcc`/`g++`. See [this blog post](http://lektiondestages.blogspot.fr/2013/05/installing-and-switching-gccg-versions.html).

**Note:** There is no binary package for libgtest on Debian, you have to install `
libgtest-dev` and build binary yourself.

**Note:** All of these are only required for building.

First clone the repo:
```shell
sudo apt-get install git
git clone -b master https://github.com/islog/leosac.git
cd leosac
git submodule init
git submodule update
```

`libzmq` and `zmqpp` are bundled with the project (using git submodules). 

CMake takes care of the build process, here's a minimal procedure to compile Leosac:
```shell
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DZMQPP_BUILD_STATIC=0 -DZEROMQ_LIB_DIR=`pwd`/libzmq/.libs/ -DZEROMQ_INCLUDE_DIR=`pwd`/../libzmq/include -DZMQPP_LIBZMQ_CMAKE=1
make
```
If you have difficulties building libzmq, install it from debian repository instead.
```shell
apt install libzmq5 libzmq3-dev
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DZMQPP_BUILD_STATIC=0 -DZMQPP_LIBZMQ_CMAKE=0
make
```
The `LEOSAC_PLATFORM` var is set to 'Unknown' by default, you can safely ignore it for now, or see **Advanced CMake flags** section for more info.

* `LEOSAC_GPROF`

CMake will add [GNU Gprof](http://en.wikipedia.org/wiki/Gprof) compilation/linking flags. This flag is for debugging purpose only and should be coupled with `-DCMAKE_BUILD_TYPE=Debug`

* `LEOSAC_BUILD_MODULES`

Unset this flag if you don't want CMake to build Leosac modules.

## Install

### Debian

We are providing packages for Debian armhf (Raspbian). Those are available at https://github.com/islog/leosac/releases and are the recommended way to install Leosac if you don't plan on modifying it.

### Other distros

You will have to follow instructions from the [Build from source](Build-and-install#build-from-source) section first.

You can change the install path specified in `-DCMAKE_INSTALL_PREFIX=/usr/local`, and then execute:
```shell
make install
```
If you have insufficient rights on the install directory, try installing as root:
```shell
sudo make install
```