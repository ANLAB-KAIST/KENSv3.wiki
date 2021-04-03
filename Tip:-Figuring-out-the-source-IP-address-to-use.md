When sending out a packet, the TCP layer has to figure out its own source IP address, because a host may have multiple IP addresses. For example, if an end-host has an Ethernet NIC and a WiFi NIC, it has two IP addresses, each corresponding to a NIC, respsectively.
In such a case, the TCP layer needs to choose, among the two IP addresses, which IP address to use as the source IP address for outgoing packets.  Given a destination address, the IP layer decides which outgoing NIC port to use and thus the source IP address, depending on the routing table. The TCP layer must refer to the IP layer for this information.
 
In KENS, you do not need to implement an IP layer routing protocol or set up routing manually.
KENS offers a prebuilt routing table and the longest prefix matching algorithm.
You just call [`RoutingInfo`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_routing_info.html) class to determine the source IP address, its corresponding outgoing NIC port, and its MAC address.


## Lookup Routing table

Use the `getRoutingTable` method to determine which NIC port to use for a specific destination IP adress.

```c++
// Inside TCPAssignment class
ipv4_t ip = /* destination IP address */ ;
int port = this->getHost()->getRoutingTable(ip); // retrieve NIC port

```

## Lookup ARP table
Look up the ARP table to obtain a MAC address for an IP address. Check [std::optional](https://en.cppreference.com/w/cpp/utility/optional) to learn how to use a return value. This method is used not in the TCP layer, but in the IP layer.

```c++
// Inside TCPAssignment class
ipv4_t ip = /* some IP address */ ;
std::optional<mac_t> mac = this->getHost()->getARPTable(ip); // retrieve MAC address
```

## Retrieve the source IP address from the NIC port
You can retrieve a specific port's IP and MAC addresses. Check [std::optional](https://en.cppreference.com/w/cpp/utility/optional) to learn how to use a return value.

```c++
// Inside TCPAssignment class
int port = /* NIC port number */ ;
std::optional<ipv4_t> ip = this->getHost()->getIPAddr(port); // retrieve the source IP address
std::optional<mac_t> mac = this->getHost()->getMACAddr(port); // retrieve the source MAC address; used only in the IP layer

```
