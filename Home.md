# Linux-3.14 build instructions

## Fetch the code and create a working branch

    git clone https://github.com/baltoboard/linux-3.14.git
    cd linux-3.14
    git checkout -b my_working_branch remotes/origin/linux-3.14_baltoboard

## Setup build environment

Ensure to have an ARM gnueabi gcc cross-compiler version lower than 4.8.0 or greater than 4.8.2 (ref: <https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/commit/?id=7fc150543c73de71859631c8a6b17e3067fe7617>).

And finally:

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabihf-

## Configure and make for XIP

    make rza1_xip_defconfig
    make xipImage
    make r7s72100-balto.dtb

## Configure and make standard 

    make rza1_defconfig
    make uImage
    make r7s72100-balto.dtb
