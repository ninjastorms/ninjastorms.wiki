This section is mainly a description of the process how we bootstrapped the initial simple versions of ev3ninja, which was only able to print a string to the serial console, but which eventually allowed us to implement more complex functionality on the Bare Metal.

This section also includes information on the communication methods we used to inspect the boot process of the EV3, which may be useful to future work on the project.

### Capture Serial Console Output
The first thing we needed to do, in order to work with the ev3 on a lower level, was establish a means of communication. During our research, we found out that the device provides a serial console interface via the first sensor port. We also found a guide on how to construct an adapter cable to translate the UART data to USB[[[1]|http://botbench.com/blog/2013/08/15/ev3-creating-console-cable/]].

The main idea here is to get a premade UART to USB converter, with 3V logic[[[2]|http://www.amazon.de/gp/product/B00AVRIDB0/ref=oh_details_o00_s00_i00?ie=UTF8&psc=1]] and an EV3/NXT cable. You need to strip off one end of the NXT cable, and connect the following pins:

3rd (red)    -> ground  
5th (yellow) -> Rx  
6th (blue)   -> Tx

After connecting the adapter to the 1st sensor port of your EV3 and the USB port of your PC, there should be a new device available, something similar to /dev/ttyUSB0. Configure the device for 115200 baud, 8 databits, 1 stopbit, no parity (115200 8N1) and you can read and write to it. We use putty, but stty and cat should work as well.

If your setup works, you should see output similar to this:

```
EV3 initialization passed!
Booting EV3 EEprom Boot Loader

        EEprom Version:   0.60
        EV3 Flashtype:    N25Q128A13B

EV3 Booting system
[...]
```

### Booting with U-Boot
The boot process of the stock image goes through a series of phases, that eventually leads to the loading of the linux kernel and the operating system initialization. The boot loader used for this is U-Boot[[[3]|http://www.denx.de/wiki/U-Boot]]. Beyond providing useful output throughout the boot process, U-Boot also provides an interactive console, by hitting the `l` key early in the process.

This interactive console allowed us to examine the initial configuration of the boot loader, and revealed that is has been configured for the following boot priorities:

```
if (there is an SD Card inserted):
  if (there is an boot.scr file):
    try to boot the boot.scr file
  else:
    try to boot a linux kernel from the SD Card
else:
  try to boot linux kernel from flash
```

We could easily utilize this behaviour to boot arbitrary code on the platform by providing a `boot.scr` file on the SD Card, responsible for loading our operating system binary into ram, and jumping to the first instruction. The details on the `boot.scr` file are covered in the [[Boot Process]] Section.

### The first "Hello World"
The open source repository of the Lego stock image includes a modified version of the U-Boot bootloader, which contains the board information required to build a working U-Boot for the platform. At this point, there are three very important factors, which allowed us to quickly and easily set up a simple hello world application on the Brick

Firstly, extracting the modified U-Boot sources was as easy as running `cp -r` in the ev3sources top level directory, and resulted in an intact source tree independent from the ev3sources code. Secondly, the configuration and build commands were easily extractable from the top-level Makefile of the ev3sources repository:
```
make CROSS_COMPILE=<toolchain-prefix> da850_omapl138_evm_config
make CROSS_COMPILE=<toolchain-prefix> all
```
And thirdly, U-Boot comes with a simple, yet powerful standalone hello-world application example integrated in its sources, which can be built alongside the actual U-Boot sources. 

It took some time and effort to extract the minimal subset of functionality necessary for a working hello world from this standalone example, which did not require the full U-Boot source tree to build, but after some time of non-recallable fiddling we had a working [[Boot Process]] and a simple hello world application on the Brick.

We have planned to improve the documentation here, by reinventing the process we went through to create the initial hello world, but due to lack of time, this has not happened yet. If you have specific questions regarding this, please do not hesitate to ask!

***
[1] - [[Creating a serial console cable|http://botbench.com/blog/2013/08/15/ev3-creating-console-cable/]]  
[2] - [[The UART converter we used|http://www.amazon.de/gp/product/B00AVRIDB0/ref=oh_details_o00_s00_i00?ie=UTF8&psc=1]]  
[3] - [[U-Boot Boot Loader|http://www.denx.de/wiki/U-Boot]]