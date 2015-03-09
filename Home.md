# Linux-3.14 build instructions

## Fetch the code and create a working branch

    git clone https://github.com/renesas-rz/linux-3.14.git
    git checkout -b my_working_branch remotes/origin/linux-3.14_baltoboard
    cd linux-3.14

## Configure and make for XIP

    make rza1_xip_defconfig
    make xipImage
    make r7s72100-balto.dtb

## Configure and make standard 

    make rza1_defconfig
    make uImage
    make r7s72100-balto.dtb
