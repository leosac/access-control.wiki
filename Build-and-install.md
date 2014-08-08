## Build from source

You will need a working Linux environment and the following packages:
* GCC 4.8+ (any C++11-compatible compiler should do)
* Git (to clone the repo)
* CMake 2.8.8 (and above)
* Boost 1.41 (and above)
* TCLAP

**Note:** All of these are only required for building.

First clone the repo:
```shell
sudo apt-get install git
git clone -b master https://github.com/islog/leosac.git
cd leosac
```

CMake takes care of the build process, here's a minimal procedure to compile Leosac:
```shell
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DLEOSAC_PLATFORM=Unknown
make
```
The `LEOSAC_PLATFORM` var is set to 'Unknown' by default, you can safely ignore it for now, or see **Advanced CMake flags** section for more info.

### Advanced CMake flags

These flags are mainly aimed for developers, and provide flexibility to the build process.

* `LEOSAC_PLATFORM`

Leosac is mainly targeted for Linux ARM Boards, so you'll want to inform CMake if you're using a specific board. This is done by setting the `LEOSAC_PLATFORM` var with your platform's name when configuring CMake. If the platform is recognized, some features or optimisations may be enabled under-the-hood. Setting an invalid name will not break anything.

Available platforms (case insensitive):
* Unknown (Default value)
* RaspberryPi
* CubieBoard
* BeagleBoneBlack

**Note:** If your platform is not available in the list, this does NOT mean its not supported, just that there's no specific tweak available for it.

Example:  `cmake .. -DLEOSAC_PLATFORM=Cubieboard`

* `LEOSAC_GPROF`

CMake will add [GNU Gprof](http://en.wikipedia.org/wiki/Gprof) compilation/linking flags. This flag is for debugging purpose only and should be coupled with `-DCMAKE_BUILD_TYPE=Debug`

* `LEOSAC_BUILD_MODULES`

Unset this flag if you don't want CMake to build Leosac modules.

## Install

### Arch Linux

Simply install the `leosac` package from [AUR](https://aur.archlinux.org/packages/?O=0&K=leosac) and you are set.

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