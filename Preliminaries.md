### Platform and Initial Resources

The Mindstorms EV3 Platform is based on an AM1808 CPU[[[1]|http://www.ti.com/product/am1808]] by Texas Instruments, for which we managed to acquire the Datasheet[[[2]|http://www.ti.com/lit/ds/symlink/am1808.pdf]] and the Reference Manual[[[3]|http://www.ti.com/lit/ug/spruh82a/spruh82a.pdf]].

Fortunately, LEGO has decided to make the stock software of the device open source[[[4]|https://github.com/mindboards/ev3sources]]. This repository unveils, among other things, that the devices are shipped running a modified version of the [[Angstrom Linux Distribution|http://www.angstrom-distribution.org/]], which is a slim linux designed for embedded systems, as well as a modified version of [[U-Boot|http://www.denx.de/wiki/U-Boot]].

It should be noted here, that there have been successful attempts at porting a Debian Wheezy to EV3, including a part of the functionality provided by the LEGO specific application, like controlling the LEDs on the front of the device. The repositories related to this Project can be found here: [[https://github.com/mindboards/ev3dev]].

A final reference that has been very useful for us was a Blog on BotBench[5].

***

[1] - [[AM1808 CPU|http://www.ti.com/product/am1808]]  
[2] - [[AM1808 CPU Datasheet|http://www.ti.com/lit/ds/symlink/am1808.pdf]]  
[3] - [[AM1808/1810 CPU Reference Manual|http://www.ti.com/lit/ug/spruh82a/spruh82a.pdf]]  
[4] - [[EV3 Stock Software Source Code|https://github.com/mindboards/ev3sources]]  
[5] - [[BotBench EV3 Tampering Blog|http://botbench.com/blog/category/robots/ev3/]]