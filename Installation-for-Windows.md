( en | [es](https://github.com/diegodlh/jamulus-es/wiki/Installation-for-Windows) )

[Home](Home) \> [Using Jamulus](Getting-Started) \> Windows installation

1. Download and install an ASIO Driver. It is recommended to use a sound card with a native ASIO driver, or install [this free ASIO driver](http://www.asio4all.org) **before** installing Jamulus.

2. **Afterwards [download and run the Jamulus Windows installer](https://sourceforge.net/projects/llcon/files/)**

3. If you get a warning notice, click on "More info" and "Run anyway" to install Jamulus. 

4. When you're done, have a look at how to setup ASIO4All (scroll down) if you you're using that, and afterwards at [Hardware Setup](Hardware-Setup).

You can also [compile your own binary](Compiling) if you feel so inclined. 

## Setting up ASIO4All
*ASIO4All is not recommended if your audio interface provides its own ASIO driver, since that might have better latency.*

First of all **close all applications** (especially those which could access your soundcard like your browser) to minimize conflicts. If you’re using the ASIO4All driver, make sure only the **correct inputs/outputs** in its control panel **are switched on**. To change them, _open Jamulus's settings_, go to _"ASIO Settings"_, enable _advanced view_ (click the tool icon on the bottom right) and open your soundcard inputs by clicking the _plus icon_ next to the soundcard name. Next _enable/disable the correct inputs/outputs_.

You may need to experiment a bit to find the right ones since every computer is a bit different. Do this while you're connected to a server to hear your instrument or voice and check if everything is correctly setup.

If nothing works, try to restart Jamulus and/or your PC.
Enabled and accessible inputs/outputs show a lit up on/off button and a play button. If you see a red cross or a yellow symbol, you might need to close other applications. More info about how to configure ASIO4All can be found in the ASIO4All manual. This can most likely be found on your desktop or in the folder where the ASIO4All binary is installed (usually `C:\Program Files (x86)\ASIO4ALL v2\`).

***

## All installed?

Have a look at [Hardware Setup](Hardware-Setup)