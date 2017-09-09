In this section is described how to setup the different enivronments you might need to work with this repository. It is recommended to use a virtualization program for these operating systems.

# CentOS
CentOS was chosen because it's free and officially supported by Xilinx. You will need an installation with GUI to be able to install Vivado.

## Vivado

### Install Vivado
Vivado HL WebPack is all we need because Zynq-7000 is included. Make sure you select _Software Development Kit (SDK)_.
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/Vivado_components.png]]

### Setup Vivado
To automatically setup your environment, I recommend to add the following lines to your `~/.bashrc`.

    export CROSS_COMPILE=arm-linux-gnueabihf-
    source <Xilinx Tools installation directory>/ISE_DS/settings64.sh # use settings32.sh on 32-bit operating systems

### Install cable drivers
You need to install the calbe drivers to be able to program the zynqberry board.

    cd <Vivado_install_dir>/data/xicom/cable_drivers/lin64/install_script/install_drivers
    sudo ./install_drivers

## Use menuconfig
To be able to use `make menuconfig`, the following package is needed:

    sudo yum install ncurses-devel

## Device tree compiler

### Install packages
The following packages are needed to build the device tree compiler from sources:

    sudo yum install flex bison

### Clone source
The sources of the device tree compiler are located in side a git repository. Therefore we need to clone it.

    git clone https://git.kernel.org/pub/scm/utils/dtc/dtc.git

### Build sources
After cloning the git repository we build the sources and create a symbolic link to our created executable.

    cd dtc/
    make
    sudo ln -s <path-to-dtc>/dtc /bin/dtc

## U-Boot

### Install additional packages
The following package is needed to successfully build an u-boot:

    sudo yum install openssl-devel

### Add u-boot tools to path
These tools are needed to build the kernel. Add `u-boot/u-boot-xlnx/tools` to your path variable by adding the following line to ~/.bashrc:

    export PATH=<path-to-u-boot/tools>:$PATH

# Links
* http://www.wiki.xilinx.com/Install+Xilinx+Tools#x-Task%20Description-Setting%20Up%20the%20Tools
* http://www.wiki.xilinx.com/Build+U-Boot
* https://git.kernel.org/pub/scm/utils/dtc/dtc.git
* http://www.wiki.xilinx.com/Build+Device+Tree+Compiler+%28DTC%29