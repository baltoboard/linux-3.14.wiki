# Linux-3.14 build instructions

## System requirements

On Ubuntu / Debian machine ensure to install the following packages

    sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat make xsltproc docbook-utils fop dblatex xmlto \
    libsdl1.2-dev xterm gcc-arm-linux-gnueabi

## Fetch the code and create a working branch

    git clone https://github.com/baltoboard/linux-3.14.git
    cd linux-3.14
    git checkout -b my_working_branch remotes/origin/linux-3.14_baltoboard

## Setup build environment

Ensure to have an ARM gnueabi gcc cross-compiler version lower than 4.8.0 or greater than 4.8.2 (ref: <https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/commit/?id=7fc150543c73de71859631c8a6b17e3067fe7617>).

You can get latest linaro gcc cross compiler at https://www.linaro.org/downloads/, in section "Linaro Toolchain for Cortex-A", line "linaro-toolchain-binaries (little-endian)", column "Linux".

And finally:

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabihf-

## Configure and make for XIP with no external RAM

    make rza1_xip_defconfig
    make xipImage
    make r7s72100-balto.dtb

## Configure and make for XIP with external RAM

    make rza1_xip_defconfig
    make menuconfig
    (change "Physical address of main memory" from 0x20000000 to 0x08000000 and exit)
    make xipImage
    make r7s72100-balto.dtb

## Configure and make standard with external RAM

    make rza1_defconfig
    make uImage
    make r7s72100-balto.dtb
