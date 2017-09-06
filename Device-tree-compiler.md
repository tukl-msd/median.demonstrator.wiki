This section describes how to build the device tree compiler.

# Prerequisites
* **Linux system:** These steps can be done on many Linux system, but I recommend Debian, because we will need excatly this distribution in other steps.
* **su(do):** We will do fancy things, so you will need super user rights on our Linux system. The following steps will use sudo.
* **Packages:** gcc flex bison git
# Download sources
The sources of the device tree compiler are located in side a git repository. Therefore we need to clone it.

    git clone https://git.kernel.org/pub/scm/utils/dtc/dtc.git

# Build sources
After cloning the git repository we build the sources and create a symbolic link to our created executable.

    cd dtc/
    make
    sudo ln -s <path-to-dtc>/dtc /bin

# Links
* https://git.kernel.org/pub/scm/utils/dtc/dtc.git
* http://www.wiki.xilinx.com/Build+Device+Tree+Compiler+%28DTC%29