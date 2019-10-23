# Repository setup

To download the repository:

```
git clone https://github.com/UofA-SPEAR/embedded
cd embedded
git submodule update --init
```

# Dependencies ##

You need to have the following tools installed:

- gcc-arm-none-eabi (GCC arm toolchain)
- make tools
- OpenOCD

# Documentation

- [ChibiOS Documentation](http://www.chibios.org/dokuwiki/doku.php?id=chibios:documentation:start)
- [STM32 Datasheet](https://www.st.com/resource/en/datasheet/stm32f303vc.pdf)
- [STM32 Reference Manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/4a/19/6e/18/9d/92/43/32/DM00043574.pdf/files/DM00043574.pdf/jcr:content/translations/en.
DM00043574.pdf)

# Installing required Tools

Note that the supported environment is Linux preferably, I will help with Windows, but I can't make guarantees.

The supported IDE is VSCode.

## VSCode

VSCode will need several extensions to work properly:

- C/C++
- cortex-debug

### Autocomplete & Linting

Note that this is not done yet, I still have to figure out how to properly integrate this in.

Probably the best way would be to add a module to the makefile that autogenerates the c_cpp_properties.json file in the .vscode folder.

### Linux

Install the gcc-arm-none-eabi toolchain.

Download it from [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).

Unpack it somewhere and make sure your $PATH points to the bin/ folder.

### Windows

Install Git Bash

Install the ARM GNU toolchain from the ARM website: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads

#### MAKE SURE YOU ADD THE TOOLCHAIN TO YOUR PATH.

It works to build the makefile using git Bash, or anything like linux for windows, but I haven't done full integration into windows yet. (mostly because windows development sucks)

## Getting started ##

First we need to clone this repository, and then we can update the submodules within it,
so that we can write the code we need.

```
git clone https://github.com/UofA-SPEAR/embedded
cd embedded
git submodule update --init
```



