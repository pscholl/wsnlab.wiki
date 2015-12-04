 Routing IP packets is an alternative to the bridging setup and will work over any network configuration. Here you create a seperate network (read IPv6 prefix) for each emulated node or tap device - remember that each executed minimal-net target application will create its own tap device/network. What you want to do is to create a Wifi running on different prefix than your WSN, and tell the node which can access both to forward IPv6 traffic between them. We will create two networks for that and tell the Linux system to forward between both. 

 Let's start the minimal-net webserver6 first:

    $ ./webserver6.minimal-net
    ifconfig tap0 up
    
    *******Contiki-3.x-1850-g5d1feac online*******
    IPV6 Addresss: [aaaa::206:98ff:fe00:232]
    IPV6 Addresss: [fe80::206:98ff:fe00:232]

 This creates the tap0 device and tells you that the webserver is now reachable on address aaaa::206:98ff:fe00:232. Great, you also learned that you have to join this aaaa::/64 network on the Linux side of things. This can be achieved by giving your node a static IPv6 address (something that the nodes typically do automatically via dhcp, which we however need to setup first):

    $ ifconfig tap0 inet6 add aaaa::2/64

 You are now able to ping the contiki node but only from your local machine. Now install the [radvd](http://www.litech.org/radvd/), if you don't know how try the [Building Linux Packages Guide](http://www.tldp.org/HOWTO/Software-Building-HOWTO.html). Once you installed the radvd you can create a configuration file in """/etc/radvd.conf""" with this content:

    interface wlan0 {
      ## (Send advertisement messages to other hosts)
      AdvSendAdvert on;
      ## IPv6 subnet prefix
      prefix bbbb::1/64 {
        AdvOnLink on;
        AdvAutonomous on;
      };
    };

 This will instruct all nodes in the wlan0 to join the bbbb::/64 network. And to consider the linux node running radvd as a possible route to all other IPv6 networks. So, imagine three nodes: a wsn node reachable on network aaaa::/64 on tap0, a linux node made of the tap0 (on the aaaa::/64) interface and the wlan0 interface (joined on the bbbb://64 network), and a third node which is connected via wifi as well (also reachable on the bbbb::/ prefix). If the third node  now wants to reach to node one it will need to direct all packets to node two, which then forwards the packets. However to get node two to do that you still need to switch on ipv6 ip packet forwarding:

    $ echo 1 > /proc/sys/net/ipv6/conf/all/forwarding

 Now again you should be able to ping the Contiki webserver from a node connected only to the wifi network.


# Material

[1]: http://www.tldp.org/HOWTO/Software-Building-HOWTO.html
[2]: http://www.litech.org/radvd/


