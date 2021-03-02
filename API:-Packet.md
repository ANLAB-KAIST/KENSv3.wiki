`class Packet` abstracts a packet.
From KENS 3.1, `class Packet` smartly allocate and deallocate its internal buffers similar to `std::unique_ptr`.


## Creating a new packet

```c++
size_t max_size = 1500;
Packet pkt(max_size);
```

## Free packets

From KENS 3.1, you don't need to free packets.

## Cloning packet 

Create a new packet from another. (They have different UUIDs)

```c++
Packet pkt_new = pkt.clone();
```

## Read and write packet

```c++

  /**
   * @param offset Start write skipping first n bytes of the given buffer.
   * @param data Data to be written in this packet.
   * @param length Length of data to be written.
   * @return Actual written bytes. If length + offset is
   * larger than the internal buffer size, some data may be truncated.
   */
  size_t writeData(size_t offset, const void *data, size_t length);

  /**
   * @param offset Start read skipping first n bytes of the internal buffer.
   * @param data Destination of the packet content.
   * @param length Length of data to be retrieved.
   * @return Actual retrieved bytes.
   */
  size_t readData(size_t offset, void *data, size_t length) const;

```

## Send packets (`E_Host.hpp`)

```c++
  /**
   * @brief This function transfers Packets among HostModules in the Host.
   * Unlike Module::Message, we use fire-and-forget policy with Packets.
   * Once you send a Packet using sendPacket, you DO NOT HAVE TO FREE THAT
   * PACKET.
   *
   * @param toModule Name of the destination HostModule.
   * @param packet Packet to be sent.
   */
  virtual void sendPacket(std::string toModule, Packet &&packet) final;
  void sendPacket(std::string toModule, const Packet &packet);
```

```c++
// Sending `pkt` to IPv4 layer

sendPacket("IPv4", pkt); // Using copy
sendPacket("IPv4", std::move(pkt)); // Using move
```

Note: do not reuse sent `pkt`. To ensure safety, please consider `std::move`.


## Receive packets (`TCPAssignment.cpp`)

```c++
void TCPAssignment::packetArrived(std::string fromModule, Packet &&packet) {
  // Remove below
  (void)fromModule;
  (void)packet;
}
```
