KENS offers the following [networking utility functions](http://anlab-kaist.github.io/KENSv3/doc/class_e_1_1_network_util.html) for ease of development.

## TCP Checksum Calculation

The `NetworkUtil::tcp_sum` function calculates TCP checksum as described in [RFC 793](https://tools.ietf.org/html/rfc793#section-3.1).
It receives `source` and `dest` IPs to construct a pseudo header. 


## Integer-Array Conversion

KENS's `ipv4_t` and `mac_t` are just aliases of `std::array`.
Use `arrayToUINT64` and `UINT64ToArray` functions to convert between `uint64_t` and the address types.

### Example

```c++
mac_t mac = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};
uint64_t mac_int = NetworkUtil::arrayToUINT64(mac);
```