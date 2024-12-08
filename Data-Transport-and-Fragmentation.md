# Data Transmission and Fragmentation Mechanism

---

In the `Q2P` system, data transmission is implemented through the UDP protocol. Due to the size limit of UDP packets, `Q2P` must support fragmenting large data into multiple smaller packets for transmission. At the same time, the system also needs to handle transmission timeouts, retries, and data packet integrity verification. This document will introduce in detail the fragmentation and transmission mechanism of data.

## Data Fragmentation and Reassembly

### Fragmentation Mechanism

Since the UDP protocol has a maximum limit on the size of each data packet, usually 65506 bytes, and the router's packet size setting is generally less than 1500 bytes, plus there is header data.
For the comprehensive consideration of security and speed, the package size of Q2P is defined as 512 bytes, and after removing the header information, the size of each body is 484 bytes.
When the data exceeds 484 bytes, `Q2P` will split the data into multiple Bodies and place them into one data packet. Each data packet will carry the HASH of this transmission, the total length (length) of the data, and a serial number (SYN), so that the receiver can process it without mixing with other transmissions and be able to reassemble it in the correct order.

## Core Code for Data Transmission and Fragmentation

In `Q2P`, the implementation of data transmission is mainly concentrated in the related functions in the `peer.go` file. Below are key code snippets for data transmission and fragmentation:

### Key Function: `Transport()`

```go
func (peer *Peer_T) Transport(rAddr *net.UDPAddr, data []byte) error {
    // Data fragmentation processing
    length := len(data)
    packetNum := length / 484
    if length % 484 != 0 {
        packetNum++
    }

    for i := 0; i < packetNum; i++ {
        start := i * 484
        end := start + 484
        if length < end {
            end = length
        }
        
        // Fragmented data packet
        body := data[start:end]
        // Send data packet
        _, err := peer.Conn.WriteToUDP(body, rAddr)
        if err != nil {
            return err
        }
    }

    return nil
}
```

### Key Function: `transportFailed()`

```go
func (peer *Peer_T) transportFailed(rAddr *net.UDPAddr, hash []byte, syns []uint32) {
    // Send TRANSPORT_FAILED message
    // hash: HASH of the failed transmission
    // syns: SYN list of lost packets, if the length is 0 it indicates a timeout
    // Users handle whether to retry or patch on their own
    // If patching is required, please call *Peer_T.TransportAPacket
    // Other operations by the user...
}
```

## Summary

The data transmission mechanism of `Q2P` ensures the reliability and integrity of data through fragmentation, timeout control, and retry mechanisms. In practical applications, the system can automatically handle packet loss, timeouts, and other network issues to ensure efficient transmission of large amounts of data. The design of data transmission and fragmentation allows `Q2P` to operate stably even in the face of unstable network environments.

---

## Navigation

Continue reading to learn more about the details of the message structure and protocol: [**Message Structure and Protocol**](06_message_structure_and_protocol.md).
