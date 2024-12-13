# Architecture and Principles

---

## Overall Architecture

The architecture of `Q2P` is based on the UDP protocol to implement peer-to-peer communication, adopting an event-driven model. The core design goal is to simplify the complexity of network communication while providing efficient and reliable transmission mechanisms. The architecture of the project mainly consists of the following components:

1. **Peer (Node)**  
   Each node (Peer) is responsible for managing connections and data transmission with other nodes. Nodes communicate with each other through the UDP protocol, and each node can act as a client or server role, participating in different network events.

2. **Event-Driven**  
   `Q2P` uses an event-driven model to manage network events. Each event triggers corresponding callback functions to handle specific communication tasks. For example, when a node joins the network, it triggers a `JOIN` event, and when a node connects to other nodes, it triggers a `CONNECT` event.

3. **Connection Management**  
   Connections between nodes are made through the UDP protocol. Each node specifies a listening port when starting up and connects to other nodes through UDP. When a node wants to join the network, it sends a connection request to other nodes in the network, triggering the corresponding connection event.

4. **Data Transmission and Fragmentation**  
   To ensure efficient transmission of large amounts of data, `Q2P` supports data fragmentation transmission. When the amount of data exceeds the maximum limit of a UDP packet, the data will be split into multiple small packets for transmission. The receiving end will reassemble these packets into the original data and hand it over to the application layer for processing.

## Working Principle

### Node Connection Process

1. **Node Startup**  
   When each node starts, it first creates a UDP listener, waiting for connection requests from other nodes. Nodes can distinguish different P2P networks by setting `NetworkID`.

2. **Joining the Network**  
   Nodes join the network by sending a `JOIN` request to known remote seed nodes (Seed Nodes). This request carries the node's `NetworkID`, identifying the network the node is in.

3. **Hole Punching Process**  
   Seed nodes will notify connected nodes to punch holes for the new node, see below for the hole punching process

5. **Connection Request**  
   A node can send a `CONNECTREQUEST` request to attempt to establish a connection with a target node. If the target node accepts the connection request, it will send a `CONNECT` message to confirm the connection.

6. **Connection Confirmation**  
   After the connection is established, both parties will confirm the successful connection through the `CONNECTED` message, and then data transmission can begin.

### Data Transmission Mechanism

`Q2P` supports fragmenting data and sending it through UDP. Each data packet is accompanied by a sequence number (SYN), and the receiver reassembles the received packets according to these numbers. To ensure the reliability of data transmission, `Q2P` also implements the following features:

- **Data Fragmentation**: When a data packet exceeds the maximum transmission size, the data will be split into multiple fragments (each fragment is a maximum of 484 bytes), and each fragment has a unique sequence number.
- **Retry Mechanism**: If the receiver does not receive the complete data within the specified time, the sender will resend the lost fragments.
- **Timeout Control**: If the data transmission times out, the system will mark it as a transmission failure and notify the relevant nodes through the `TRANSPORT_FAILED` message.

### Events and Callbacks

Events in `Q2P` are divided into different types, and each event can trigger corresponding callbacks. The following are all event types:

- **JOIN**
- **TOUCHREQUEST**
- **TOUCH**
- **TOUCHED**
- **CONNECTREQUEST**
- **CONNECT**
- **CONNECTED**
- **CONNECT_FAILED**
- **OPTIONS**
- **OPTIONSFEEDBACK**
- **TRANSPORT**
- **TRANSPORT_FAILED**

### Packet Structure

The structure of the data packet is the core part of the `Q2P` protocol. Data packets are divided into header and data parts. The header contains information such as protocol version, event type, and node `NetworkID`. The data part contains the actual transmitted data.

The format of the data packet is as follows:

| Field          | Description                     | Length (bytes) |
| --------------- | ------------------------------- | --------------- |
| `NetworkID`     | Network identifier              | 2               |
| `Event`         | Event type (e.g., JOIN, CONNECT, etc.) | 2               |
| `Data`          | Data part (may contain additional data, such as IP address, message, etc.) | Variable length |

## Connection and Data Transmission Flowchart

The following is the flowchart of node connection and data transmission, showing the whole process from node joining the network to data transmission.

```mermaid
graph TD
    A[Node Startup] --> B[Create UDP Listener]
    B --> C[Set NetworkID]
    C --> D{Whether there are seed nodes}
    D --> |Yes| D1[Send Join Network Message]
    C --> D2[Wait for Connection Request]

    %% JOIN event handling
    D1 --> K[Establish NAT Traversal Connection]
    K --> L[Join Network]
    L --> M[Get All Nodes]
    M --> N{Whether the number of connections over the maximum}
    N --> |No| N1[Request to Connect to Node]
    N1 --> G1[Establish Connection]
    G1 --> Q

    %% Enter different processing logic after receiving connection request
    D2 --> E1[Receive Connection Request]
    E1 --> F2{Whether the number of connections over the maximum}
    F2 --> |No| G1

    %% Data transmission event handling
    Q[Start Data Transmission] --> R1{Whether the number of data packets correct}
    R1 -->|No| R12[Notify Sender]

```

---

## Navigation

Continue reading to learn more about the details of system modules and functional logic: [Modules and Logic](03_modules_and_logic.md).
