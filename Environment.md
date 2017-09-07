In this section is described how to setup the different enivronments you might need to work with this repository. It is recommended to use a virtualization program for these operating systems.

## CentOS
CentOS was chosen because it's free and officially supported by Xilinx. You will need an installation with GUI to be able to install Vivado.

### Install Vivado
Vivado HL WebPack is all we need because Zynq-7000 is included. Make sure you select _Software Development Kit (SDK)_.
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/Vivado_components.png]]

### Setup Vivado
To automatically setup your environment, I recommend to add the following lines to your `~/.bashrc`.

    export CROSS_COMPILE=arm-linux-gnueabihf-
    source <Xilinx Tools installation directory>/ISE_DS/settings64.sh # use settings32.sh on 32-bit operating systems

# Links
* http://www.wiki.xilinx.com/Install+Xilinx+Tools#x-Task%20Description-Setting%20Up%20the%20Tools