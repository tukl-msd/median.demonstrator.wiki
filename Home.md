# Hardware Median Filter Demonstrator on Zynqberry

This project consists of several repos:
* https://github.com/tukl-msd/median.demonstrator - Main repo with Wiki
* https://github.com/tukl-msd/median.demonstrator.internal
* https://github.com/tukl-msd/median.demonstrator.linux-xlnx
* https://github.com/tukl-msd/median.demonstrator.u-boot-xlnx


## Setup a development environment

[[Setup Environment|Environment]]

## Setup the Zynqberry

1. [[Create a FSBL|FSBL]]
2. [[Create an U-Boot|u boot]]
3. [[Create BOOT.bin|BOOT.bin]]
3. [[Create a device tree|Device Tree]]
3. [[Compile the Kernel|Kernel]]
4. [[Create a root file system|Root file system]]
5. [[Format SD Card|SD card]]

## Architecture
### Driver overview and dependencies:
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/Aufbau.png]]

### FPGA overview
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/system.PNG]]

### Video output hardware
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/Video_out.PNG]]

### Video input hardware
[[https://github.com/tukl-msd/median.demonstrator/blob/master/wiki_pictures/Video_in.PNG]]
