# Things to install

- Git
- ChibiStudio (from [here](https://osdn.net/projects/chibios/))

# Repository setup

To download the repository:

```
git clone https://github.com/UofA-SPEAR/embedded
cd embedded
git submodule update --init
```


## Dependencies ##

You need to have the following tools installed:

- gcc-arm-none-eabi (GCC arm toolchain)
- make tools
- OpenOCD

## Documentation

- [ChibiOS Documentation](http://www.chibios.org/dokuwiki/doku.php?id=chibios:documentation:start)
- [STM32 Datasheet](https://www.st.com/resource/en/datasheet/stm32f303vc.pdf)
- [STM32 Reference Manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/4a/19/6e/18/9d/92/43/32/DM00043574.pdf/files/DM00043574.pdf/jcr:content/translations/en.
DM00043574.pdf)

### Windows

Install Git Bash

Install the ARM GNU toolchain from the ARM website: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads

It works to build the makefile using git Bash, or anything like linux for windows, but I haven't done full integration into windows yet. (mostly because windows development sucks)

## Getting started ##

First we need to clone this repository, and then we can update the submodules within it,
so that we can write the code we need.

```
git clone https://github.com/UofA-SPEAR/embedded
cd embedded
git submodule update --init
```


# Linux

Install the gcc-arm-none-eabi toolchain.

Download it from [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).


Unpack it somewhere and make sure your $PATH points to the bin/ folder.

Instructions coming.

# Windows

I haven't gotten windows set up yet. As of right now the official stance is to install Linux either natively or in a virtual machine and go from there.

# Mac

Same as windows.