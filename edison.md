# Intel Edison
## Contents
1. [Useful Links](#1-useful-links)
2. [Installation](#2-installation)
3. [Package Control](#3-package-control)
4. [Tips and Tricks](#4-tips-and-tricks)



## 1. Useful Links
First off, some useful links:
* [Breakout Board Hardware Guide](http://www.intel.com/support/edison/sb/CS-035252.htm)
* [Intel Edison Downloads](https://software.intel.com/en-us/iot/hardware/edison/downloads)
* [Edison Yocto release 2.1 direct link](http://downloadmirror.intel.com/25384/eng/edison-iotdk-image-280915.zip)
* [2.1 release notes](http://www.intel.com/support/edison/sb/CS-035253.htm) (includes a list of known bugs, and some tips for resolved issues)
* [MRAA main page](https://github.com/intel-iot-devkit/mraa) and [Edison specifics](https://github.com/intel-iot-devkit/mraa/blob/master/docs/edison.md) (includes breakout pin table)



## 2. Installation
The standard Intel Edison we use in the ES group currently runs with the latest prebuilt Yocto release image provided by Intel. The [Yocto Project](https://www.yoctoproject.org/about) build system can be used to create an embedded Linux for the Edison with e.g. a custom kernel, preinstalled packages and configurations, device drivers, partitioning, etc.  
However the image provided by Intel is more than sufficient for most applications and is easily installed and ready-to-go.  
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
10. It is recommended to connect to a WiFi and use ssh any time you want to work on the Edison. The serial connection is sometimes not very reliable and should be used only for debugging if needed.



## 3. Package Control



## 4. Tips and Tricks



