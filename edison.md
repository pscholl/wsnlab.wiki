# Intel<sup>&reg;</sup> Edison
## Contents
1. [Useful Links](#1-useful-links)
2. [Installation](#2-installation)
3. [Package Control](#3-package-control)
4. [MRAA](#4-mraa)
5. [Tips and Tricks](#5-tips-and-tricks)



## 1. Useful Links
First off, some useful links:
* [Breakout Board Hardware Guide](http://www.intel.com/support/edison/sb/CS-035252.htm)
* [Intel<sup>&reg;</sup> Edison Downloads](https://software.intel.com/en-us/iot/hardware/edison/downloads)
* [Edison Yocto release 2.1 direct link](http://downloadmirror.intel.com/25384/eng/edison-iotdk-image-280915.zip)
* [2.1 release notes](http://www.intel.com/support/edison/sb/CS-035253.htm) (includes a list of known bugs, and some tips for resolved issues)
* [MRAA main page](https://github.com/intel-iot-devkit/mraa) and [Edison specifics](https://github.com/intel-iot-devkit/mraa/blob/master/docs/edison.md) (includes breakout pin table)
* [OPKG reference](https://wiki.openwrt.org/doc/techref/opkg)



## 2. Installation
The standard Intel<sup>&reg;</sup> Edison we use in the ES group currently runs with the latest prebuilt Yocto release image provided by Intel<sup>&reg;</sup>. The [Yocto Project](https://www.yoctoproject.org/about) build system can be used to create an embedded Linux for the Edison with e.g. a custom kernel, preinstalled packages and configurations, device drivers, partitioning, etc.  
However the image provided by Intel<sup>&reg;</sup> is more than sufficient for most applications and is easily installed and ready-to-go.  
You may also try the [Ubilinux](http://www.emutexlabs.com/ubilinux) distribution for the Edison, but the rest of this guide assumes you want to use the Yocto image.  
It also assumes you use a linux system as your host PC.
If you are using Windows, you can follow [this guide](https://software.intel.com/en-us/get-started-edison-windows-step1#minibreakout), and ignore the IDE parts if you are not interested.

Note: If you don't use this method to install the image, the Edisons internal flash might not be repartitioned. This will work as well, but might lead to some problems later on.

1. Assemble the Edison with the Mini Breakout Board. Refer to the Hardware Guide if necessary.
2. On the Download page, download the "Yocto complete image" (currently Release 2.1) and extract it on your PC.
3. In the extracted folder, run `./flashall.sh` to begin flashing the software to the edison.
4. When prompted, connect the Breakout Board with attached Edison via *both* USB cables to your PC.
5. The script should recognize the board and continue the installation. Follow on-screen instructions.
6. When finished, the Edison automatically reboots, which might take some time the first time after flashing.
7. Connect to the Edison via your serial USB tty by running `sudo screen /dev/ttyUSB0 115200`. You might have to press `Enter` once or twice to have something show up.
8. Log in with user `root` and no password.
9. Run `configure_edison --setup`. Here you set your password for the root user, the device name, and connect to a WiFi if available.
10. It is recommended to connect to a WiFi and use ssh any time you want to work on the Edison. The serial connection is sometimes not very reliable and should be used only for debugging or if no WiFi is available.



## 3. Package Control
The current Yocto distribution uses the [opkg](https://wiki.openwrt.org/doc/techref/opkg) software package manager, originally developed for the OpenWRT operating system but is now maintained by the Yocto project. It works very similar to other package managers:

    opkg update
    opkg install <pkg>
    opkg remove <pkg>

The current Yocto image comes preconfigured with many useful packages and a basic package repository. For a lot of other packages however additional sources must be configured. This can be done via the user package sources file

    /etc/opkg/base-feeds.conf

where each line represents an additional source for opkg to look for packages. A good source for a lot of useful software is [AlexT's Edison repo](http://alextgalileo.altervista.org/edison-package-repo-configuration-instructions.html).  
Add

    src/gz all http://repo.opkg.net/edison/repo/all
    src/gz edison http://repo.opkg.net/edison/repo/edison
    src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32

to your `base-feeds.conf` and run `opkg update`.

Additionally we have started maintaining a [package repository](https://github.com/sboettcher/edirepo) of our own, where we can add or own software binaries or prebuilt software packages that might not be available elsewhere.  
Add

    src/gz edirepo https://github.com/sboettcher/edirepo/raw/master

to your `base-feeds.conf` and run `opkg update`.

Finally, a useful command to search for software packages is to grep on the list of available packages:

    opkg list | grep <search>



## 4. MRAA
[MRAA](https://github.com/intel-iot-devkit/mraa) is a low-level library for a number of communication protocols on linux-based embedded systems. Among others, it also supports the Edison and has APIs written in C/C++, Java, Python and Node.js. Basically, mraa is your best friend when it comes to using GPIO, I²C, SPI, PWM or UART on the Edison.  
It should be ready to use on the Yocto image, and can be updated with `opkg install mraa`.

TBC



## 5. Tips and Tricks



