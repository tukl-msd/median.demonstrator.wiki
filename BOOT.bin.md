# Prerequisites

* **FSBL:** A _FSBL.elf_ file is needed at location `.../median.demonstrator/FSBL/`.
* **Bitstream:** A _ZynqberryMinimalDesign_wrapper.bit_ file is needed at location `.../median.demonstrator/zynqberry_minimal/Output/`.
* **U-BOOT:** A _u-boot.elf_ file is needed at location `.../median.demonstrator/u-boot/`.

# Create a BOOT.bin
Execute the following command in `.../median.demonstrator/BOOT/`:

    ./boot.sh

# Load the BOOT.bin to the QSPI-Flash on the Zynqberry
Connect the Zynqberry to your PC. Open Xilinx SDK. Click on `Xilinx Tools > Program Flash`. Select as image file the newly created BOOT.bin in `.../median.demonstrator/BOOT/`. Program the flash.