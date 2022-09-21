# Linux

Linux is the environment supported for development. Thankfully, UofA students can get VMware for free, and setting up a Linux virtual machine is very simple. 

## Installing VMware

Go to [onthehub](ualberta.onthehub.com) and login with your UofA CCID and password. Under products for students will be a version of VMWare workstation pro, (as of writing this, its 16.x). Add it to your cart and check it out to obtain a product key.

Now you can simply [download and install VMWare](https://www.vmware.com/ca/products/workstation-player/workstation-player-evaluation.html). During the installation practice it will ask for your product key.

## Installing Ubuntu
Go to the [Ubuntu Download Page](https://ubuntu.com/download/desktop) and downloaded the current LTS version of Ubuntu. Once its downloaded, open up VMWare.  The setup process is pretty easy, [here](https://www.youtube.com/watch?v=9rUhGWijf9U) is a video going over it in detail


## VSCode

VScode is the main IDE supported. Go to [their website](https://code.visualstudio.com/) to download it. Once in VScode, you will need to install the extension for C/C++, CMake, CMake tools, and Cortex Debug. 

## Installing tools

### ARM Toolchain

Go [here](https://developer.arm.com/downloads/-/gnu-rm), download the toolchain and extract it somewhere, (I placed mine in ~/tools/gcc-arm-none-eabi-10.3-2021.10). We need to add the bin folder of the toolchain to our $PATH, so open .bash_profile with your preferred text editor
 and add the following: 

```
export PATH="$PATH:<FULL PATH TO YOUR TOOLCHAIN BIN FOLDER>"
```
In my case, the full path was /home/jack/tools/gcc-arm-none-eabi-10.3-2021.10/bin

After this, run `source .bash_profile` so BASH starts using the new file.

### openOCD

Simply enter the following into your terminal:

```
sudo apt install make libtool pkg-config autoconf automake build-essential git libusb-1.0-0-dev
git clone git://git.code.sf.net/p/openocd/code openocd
cd openocd
./bootstrap
./configure
# After you configure, make sure ST-Link support is enabled
make -j
sudo make 

```
## Cmake


```
sudo apt install cmake ninja-build
```
## Setting everything up
Run the following to code the embedded repo and download submodules

```
git clone https://github.com/UofA-SPEAR/embedded
```
cd embedded
git submodule update --init


Enter the blinky directory with `cd examples/blinky` and open VSCode with `code .`. Bring up the VScode command pallet with CTRL-SHIFT-P and find the CMAKE command for selecting a kit. Select the option which has "arm-none-eabi" in it.

After this it should be ready to run. Press F5 or select Run > Start Debugging to build. If your results look something like the image below, then its probably working


![temp](https://user-images.githubusercontent.com/55570002/189536355-6561c840-9296-47d6-87ee-bcf36f9ab2f4.png)


If its still not working, the issue is probably either with  CMake, or your $PATH. Check that the toolchain is added to your path and make sure you have the right CMake kit selected. Ask for help if you still have no luck.






