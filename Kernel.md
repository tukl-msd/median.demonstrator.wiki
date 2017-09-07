This section describes how to configure and build the kernel. All commands are executed in 'kernel/linux_xlnx/'.

# Prerequisites
* Git repository cloned with `--recursive`

# Clean up
If you already worked with the kernel, I recommend to clean up everything to be sure only new things are taken.

    make mrproper

# Configure
Use the following command to load the standard config for zynqberry:

    make ARCH=arm zynqberry_defconfig

To apply changes to the configuration use the following command:

    make ARCH=arm menuconfig

# Build
Before you can build the kernel, you need to build the u-boot. To build the kernel use the following command:

    make ARCH=arm UIMAGE_LOADADDR=0x8000 uImage

# Links
* http://www.wiki.xilinx.com/Build+Kernel