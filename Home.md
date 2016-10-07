# Welcome to the wsnlab wiki!

The project goal of this course is to build a Distributed Pixel Network (DisPixNet). Based on the Edison [^1] with the Platypus and wsnedi daughterboard, we will build a network of sensor nodes with an attached display and a large number of Sensors. This wiki is to provide information about the projects of each group and to collect information, gotchas and solutions.

## Additional repositories

with some tools for the wsnlab: https://github.com/sboettcher/edirepo

Create a file ```/etc/opkg/wsnlab.conf``` on your edison with this content:

    src/gz edirepo https://github.com/sboettcher/edirepo/raw/master

and run ```opkg update```
