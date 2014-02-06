### Operating System
During the setup of the ev3ninja project, we decided that for simplicity's sake we require that the development environment for work on the project shall be hosted on linux. This allows us to rely on the cross compile capabilities of gcc, and to unify our build and deployment process using Makefiles. It may be possible to set the Development Environment up on a Windows or MacOSX Box as well, but we have not looked into that. If you manage to do it, and have suggestions for improvements on the deployment process that would enable deployment and development on other operating systems as well, while not sacrificing the simplicity of the build process or adding too much redundancy, please send a pull request and we will review your changes. 

### Toolchain
The original sources, that is, the README of the ev3sources repository, recommends to use the arm-none-linux-gnueabi prefixed toolchain available from CodeSourcery, in version 2009q1-203, available from here: [[http://go.mentor.com/2ig4q]].

However, this toolchain is designed for Linux Targets, which lead to problems regarding undefined references to glibc when compiling for Bare Metal Arm, so instead we provide a script in the ev3ninja repository capable of creating and setting up an arm-none-eabi prefixed toolchain based on newlib instead of glibc, which allows us to play around with the compiler flags a little more. For example, using the arm-none-linux-gnueabi prefixed toolchain lead to undefined references to \`raise' in \`__eabi_idiv0', if the project was compiled with \`-Os'. The toolchain created by the script does not suffer from this, and hence allows us to create more compact assembly.

The toolchain creation script was created following a Guide by Adam Kunen[[[1]|http://www.kunen.org/uC/gnu_tool.html]]

The Creation of the toolchain is configurable in three ways. First, you can choose an installation prefix (default: /usr/local) by defining PREFIX in the environment prior to the execution of the script. Second, you can change the directory where temporary files are kept (default: /tmp) by defining BUILDROOT in the environment, and Third, you can add additional makeflags, for example \`-j2' by defining MFLAGS in the environment.

The script will try to fetch all required packages via wget. If a fetch fails, you can manually provide package replacements by downloading the requested file to $BUILDROOT/orig/. 

Since the Creation of the toolchain may fail very easily (It took us a couple of tries to get it right) it is not recommended to use excessive make parallelism to speed up the build process, as causes for warnings and errors might get jumbled up through the parallel make output. You have been warned.

Oh, and if you restart the script, it has to rebuild everything from scratch. Sorry about that.

### Makefile Configuration and Targets
The build and deployment process can be configured in the toplevel Makefile of the ev3ninja repository.
The variables in question are:

* **PREFIX** - allows to switch between toolchains (default: arm-none-eabi-)
* **SDDEV** - the device for the first partition of your deployment SD Card (see Deployment below)
* **SDMNT** - an arbitrary mount point. will be created if it does not exist
* **LOADADDR** - the memory adress ev3ninja will be loaded to. (change at your own risk)

There are some useful targets defined in the top level makefile, including

* **all** - this is the default target, it builds the ev3ninja binary as well as the .bin and .srec files
* **clean** - does what you would expect
* **disas** - build the ev3ninja binary and dump the disassembly to en3ninja.asm
* **deploy** - mount SDDEV to SDMNT, create boot.scr, copy boot.scr and ev3ninja.bin to SD Card, unmount (see also [[Boot Process]])

### Deployment
Correctly executing \`make deploy' requires a Micro SD Card with a FAT32 formatted first partition large enough to hold the operating system (currently ~40KB) to be available via SDDEV. The deploy target will mount the device, and copy a boot.scr and the created .bin file to the partition (see also [[Boot Process]]). After that, the target unmounts the partition.

It is crucial for this part, that you configure the makefile correctly. If you have it configured incorrectly, i.e. set a wrong device, the deployment will fail and may even damage your system. You have been warned.

If you successfully deployed the ev3ninja to the MicroSD Card, insert the Card to your EV3 (keep a pair of flat-nosed pliers ready) and start the EV3. If your deployment worked correctly, the EV3 will flash its LEDs green three times, signalling the successful boot of ev3ninja, and you should see "This is EV3 NinjaStorms" on the serial Console (again, see [[Boot Process]])

After that, the system should follow whatever application code you implemented.

***
[1] - [[Building the GNU ARM Toolchain for Bare Metal|http://www.kunen.org/uC/gnu_tool.html]]