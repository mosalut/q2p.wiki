# Project Overview

---

## Project Introduction

`Q2P` is a point-to-point (P2P) network communication library implemented based on the UDP protocol. It aims to support connection and data exchange between multiple nodes through a concise event-driven and data transmission protocol. The library is written in Go language and provides a simple way to implement device connection, communication, and data transmission in P2P networks.

## Main Features

- **Network Event-Driven**: Supports handling various network events (such as connection requests, data transmission, etc.).
- **Efficient Data Transmission**: Based on the UDP protocol for efficient data transmission, ensuring reliable data transmission.
- **Transmission Timeout and Retry**: Handles packet loss, timeouts, and other issues during data transmission to ensure high availability.
- **Data Fragmentation and Reassembly**: Supports fragmentation transmission of large amounts of data and automatic retry after transmission failure.

## Technology Stack

- **Programming Language**: Go language (Go 1.22+)
- **Network Protocol**: UDP (User Datagram Protocol)
- **Data Transmission Mechanism**: Fragmented transmission
- **Timeout or Packet Loss Handling**: Defined by the user

## Goals

- Implement efficient and reliable point-to-point communication, suitable for various real-time application scenarios, such as file transfer, instant messaging, etc.
- Provide a concise API for developers to easily integrate P2P communication features.
- Support large-scale node connections and efficient management through network events and callback mechanisms.

## Why
- Since some other P2P network libraries use UPnP for NAT traversal, or use relays to transmit data. The former requires users to manually configure the router, while the latter consumes a lot of network resources. Therefore, Q2P uses TURN to implement a P2P network library.

## Shortcomings
- Due to limited time and testing environment, this version currently does not determine the NAT type of the route. Now Full Cone NAT type can be fully penetrated successfully, others depend on luck. If interested developers can improve it, or we will do it later if we have time.

## Project Structure

The following is the directory structure of the `Q2P` project:

```
/q2p
├── config.go               # Configuration file, manages the global configuration parameters of the system
├── event.go                # Defines constants for various network events
├── peer.go                 # Defines the Peer (node) structure and its connection, data transmission logic with other nodes
├── q2p.go                  # Defines the network event handling logic between nodes, responsible for data packet sending, receiving, and processing
├── transmission.go         # Implements data fragmentation, sending, receiving, and retry mechanism
├── q2p_test.go             # Used to test the entire P2P network communication process
├── go.mod                  # Go dependency management file, defines the module and dependencies of the project
```

### File Description

1. **`config.go`**
   - **Function**: Defines the global configuration of the system, mainly setting the maximum number of connections (`connection_num`). Provides the `Set_connection_num()` function to set the maximum number of connections.
   - **Purpose**: `config.go` provides some basic configuration values that can be adjusted as needed.

2. **`event.go`**
   - **Function**: Defines constants for multiple network events, such as `JOIN`, `TOUCHREQUEST`, `TRANSPORT`, etc. These constants are used to identify different states or requests in node communication.
   - **Purpose**: Through these event constants, each data packet or request can be clearly identified with the corresponding operation type. Different parts of the code use these constants to judge and handle different types of events.

3. **`peer.go`**
   - **Function**: Defines the `Peer_T` type and its related methods, representing a node in a P2P network. It mainly implements functions such as node creation, listening, connection request, data sending and receiving.
   - **Purpose**: `peer.go` handles the connection and data communication between nodes, responsible for accepting network requests and responding to them accordingly. The `Run()` method is used to start UDP listening and process data from other nodes.

4. **`q2p.go`**
   - **Function**: Responsible for handling network event logic, calling corresponding functions based on event type to handle data transmission. Includes handling various events such as `JOIN`, `CONNECT`, `TRANSPORT`, etc., and is responsible for data processing, transmission, and error handling.
   - **Purpose**: The core of the project, `q2p.go` file is responsible for event handling at the network layer. Node-to-node data transmission, connection establishment, and network event callbacks are all processed through methods in this file.

5. **`transmission.go`**
   - **Function**: Implements data fragmentation transmission and error reporting mechanism. Main functions include data splitting (fragmentation), reassembly. It maintains the sequence number (SYN) of data packets to ensure the order of data packets.
   - **Purpose**: For large data transmission, `transmission.go` ensures that data can be fragmented and processed, and in case of data loss, it sends error information to the sender, who decides how to proceed with subsequent processing, thus achieving reliable data transmission.

6. **`q2p_test.go`**
   - **Function**: Used to test the entire P2P network communication process. It simulates the startup of nodes, data transmission, etc., and verifies whether the transmitted data is correct through callback functions.
   - **Purpose**: Through the unit test file, developers can ensure the normal operation of each module under different circumstances, ensuring the correctness and reliability of data transmission.

7. **`go.mod`**
   - **Function**: Go dependency management file, used to specify the module and dependencies of the project. It defines the required Go version and external packages that the project depends on.
   - **Purpose**: Go module management file, ensuring that the project can correctly introduce and manage its dependencies.

---

## Navigation

Please continue reading the following sections to understand the detailed architecture design and working principles: [Architecture Design and Principles](02_architecture_and_principles.md).
