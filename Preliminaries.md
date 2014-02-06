### Platform and Initial Resources

The Mindstorms EV3 Platform is based on an AM1808 CPU[[[1]|http://www.ti.com/product/am1808]] by Texas Instruments, for which we managed to acquire the Datasheet[[[2]|http://www.ti.com/lit/ds/symlink/am1808.pdf]] and the Reference Manual[[[3]|http://www.ti.com/lit/ug/spruh82a/spruh82a.pdf]].

Fortunately, LEGO has decided to make the stock software of the device open source[[[4]|https://github.com/mindboards/ev3sources]]. This repository unveils, among other things, that the devices are shipped running a modified version of the [[Angstrom Linux Distribution|http://www.angstrom-distribution.org/]], which is a slim linux designed for embedded systems, as well as a modified version of [[U-Boot|http://www.denx.de/wiki/U-Boot]] as Boot Loader.

It should be noted here, that there have been successful attempts at porting a Debian Wheezy to EV3, including a part of the functionality provided by the LEGO specific application, like controlling the LEDs on the front of the device. The repositories related to this Project can be found here: [[https://github.com/mindboards/ev3dev]].

A final reference that has been very useful for us was a Blog on BotBench[[[5]|http://botbench.com/blog/category/robots/ev3/]].

### The Goal of ev3ninja

Ninja leave no footprints. What we originally wanted to achieve with ev3ninja was to create a lean real-time operating system for the ev3 hardware, capable of controlling the devices hardware and periphery. That is, being able to control the Device, and be able to do simple jobs and execute real-time applications, while being as small as possible, and leaving the original firmware intact.

### Current Project Status

ev3ninja in its current form is capable of booting, and controlling the LEDs and Buttons on the front of the device, as well as a subset of the available sensors and actuators provided by Lego. There is no real interactivity yet, as you would expect it from a modern operating system. Instead, you have to compile and deploy your application together with the operating system code each time you change your application.

An example application of our operating system can be seen in this youtube video, where we set up a PID controller on a simple segway construction using ev3ninja: [[http://www.youtube.com/watch?v=-t5TSZjHqMg]]

***

[1] - [[AM1808 CPU|http://www.ti.com/product/am1808]]  
[2] - [[AM1808 CPU Datasheet|http://www.ti.com/lit/ds/symlink/am1808.pdf]]  
[3] - [[AM1808/1810 CPU Reference Manual|http://www.ti.com/lit/ug/spruh82a/spruh82a.pdf]]  
[4] - [[EV3 Stock Software Source Code|https://github.com/mindboards/ev3sources]]  
[5] - [[BotBench EV3 Tampering Blog|http://botbench.com/blog/category/robots/ev3/]]