( en | [es](https://github.com/diegodlh/jamulus-es/wiki/Installation-for-Windows) )

[Home](Home) \> [Using Jamulus](Getting-Started) \> Windows installation

1. Download and install an ASIO Driver. It is recommended to use a sound card with a native ASIO driver, or install [this free ASIO driver](http://www.asio4all.org) **before** installing Jamulus.

2. **Afterwards [download and run the Jamulus Windows installer](https://sourceforge.net/projects/llcon/files/)** (or [compile Jamulus yourself](Compiling) if you feel inclined). 

3. If you get a warning notice, click on "More info" and "Run anyway" to install Jamulus. 

4. When you're done, have a look at how to setup ASIO4All (scroll down) if you you're using that, and [Hardware Setup](Hardware-Setup).

## Setting up ASIO4All
*ASIO4All is not recommended if your audio interface provides its own ASIO driver, since that might have better latency.*

First of all close all applications (especially those which could access your soundcard) to minimize conflicts. If you’re using the ASIO4All driver, make sure the correct inputs/outputs in its control panel are switched on: open Jamulus's settings, go to "ASIO Settings", enable advanced view (click the tool icon on the bottom right) and open your soundcard inputs by clicking the plus icon next to the soundcard name. Next enable/disable the correct inputs/outputs. You may need to experiment a bit to find the right ones since every computer is a bit different. Do this while you're connected to a server to hear your instrument or voice. If nothing works, try to restart Jamulus or your PC. More info can be found in the ASIO4All manual which can most likely be found on your desktop.

***

## All installed?

Have a look at [Hardware Setup](Hardware-Setup)