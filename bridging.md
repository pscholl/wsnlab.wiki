 One possiblity to connect your simulated Contiki (and real) nodes to other IPv6 networks is via a Router. By configuring a second network (i.e. a different prefix), the route advertisment (radvd) and a few static routes you can direct IP traffic to your WSN. Alternatively you can setup up a network bridge - a node that simply copies packets between two interfaces. The only caveat is that you have to run the Edison in [AP mode](https://software.intel.com/en-us/getting-started-with-ap-mode-for-intel-edison-board).

 So switch your Edison into AP mode (hold down PWR button between 3-7 seconds, a WiFi network with Edison-xx will be there, or check [[here |http://rwx.io/blog/2015/08/16/edison-wifi-config/]]. Then we create a new bridge interface and add the wlan0 and tap0, tap1 ... tapX interface of each emulated Contiki process to the bridge. The same setup can be used whether you simulate nodes in Cooja (and use tunslip or the native-border-router), emulate contiki nodes natively or run on a real device (which also hands over its IP packets via the tap mechanism):

    $ brctl addbr br0
    $ brctl addif br0 wlan0
    $ brctl addif br0 tap0
    $ ifconfig br0 up          # start up the bridge

 Now join the Wifi network with your local machine, join the aaaa::/64 network by statically configuring your network interface (with ifconfig on linux for example, or a dialog on windows). After that you should be able to ping6 and connect to the global IPv6 address Contiki tells you when you start the process, or the IPv6 addresses listed in Cooja. HINT: figure out a way to execute the above commands whenever a tap device is created.

# Getting around the AP limitations

 Bridging in Client mode is not possible because of [[reasons | https://wiki.openwrt.org/doc/howto/clientmode#bridged_client_mode_issues]]. 

Maybe this is possible in Ad-Hoc mode? -> No. 

Or enabling [[WDS Mode | https://wiki.openwrt.org/doc/howto/clientmode#solution_using_wds]]. You can enable WDS mode with the 'iw' tool ([[Download | http://repo.opkg.net/edison/repo/core2-32/iw_3.15-r0_core2-32.ipk]] from [[AlexT's Galileo & Edison pages | http://alextgalileo.altervista.org/index.html]]):

    iw wlan0 set 4addr on

Also the Ethernet Bridging Howto [[3 | https://openvpn.net/index.php/open-source/documentation/miscellaneous/76-ethernet-bridging.html]] might contain useful information.

# Material

1. http://bwachter.lart.info/linux/bridges.html
2. https://communities.intel.com/thread/56094?start=0&tstart=0
3. https://openvpn.net/index.php/open-source/documentation/miscellaneous/76-ethernet-bridging.html