When sending out a packet, the TCP layer has to figure out its own source IP address, because a host may have multiple IP addresses. For example, if an end-host has an Ethernet NIC and a WiFi NIC, it has two IP addresses, each corresponding to a NIC, respsectively.
In such a case, the TCP layer needs to choose, among the two IP addresses, which IP address to use as the source IP address for outgoing packets.  Given a destination address, the IP layer decides which outgoing NIC port to use and thus the source IP address, depending on the routing table. The TCP layer must refer to the IP layer for this information.
 
In KENS, you do not need to implement an IP layer routing protocol or set up routing manually.
KENS offers a prebuilt routing table and the longest prefix matching algorithm.
You just call [`RoutingInfo`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_routing_info.html) class to determine the source IP address, its corresponding outgoing NIC port, and its MAC address.


## Lookup Routing table

You can use `getRoutingTable` method to determine which port to use for a specific IP.

```c++
ipv4_t ip = /* some IP address */ ;
int port = getRoutingTable(ip); // retrieve NIC port

```

## Lookup ARP table
You can lookup ARP table to obtain a MAC address. Check [std::optional](https://en.cppreference.com/w/cpp/utility/optional) to learn how to use a return value.

```c++
ipv4_t ip = /* some IP address */ ;
std::optional<mac_t> mac = getARPTable(ip); // retrieve MAC address
```

## Retrieve port information
You can retrieve a specific port's IP and MAC addresses. Check [std::optional](https://en.cppreference.com/w/cpp/utility/optional) to learn how to use a return value.

```c++
int port = /* some port number (physical) */
std::optional<ipv4_t> ip = getIPAddr(port); // retrieve IP address
std::optional<mac_t> mac = getMACAddr(port); // retrieve MAC address

```
