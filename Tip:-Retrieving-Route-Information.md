When send a packet, you have to select which port (physical) to use.
In that case, you can do *routing* to determine route taken by a packet from source to destination.
In KENS, you do not have to implement a routing protocol or set routing manually.
KENS offers prebuilt routing table and longest prefix matching algorithm.
You just can use [`RoutingInfo`](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_routing_info.html) class to determine port, MAC address, and IP address.


## Lookup Routing table

You can use `getRoutingTable` method to determine which port to use for a specific IP.

```c++
ipv4_t ip = /* some IP address */ ;
int port = getRoutingTable(ip); // retrieve port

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
