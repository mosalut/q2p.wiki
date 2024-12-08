# Connection and Communication Process

---

In the `Q2P` system, node-to-node connections and communications are implemented through the UDP protocol, and the system uses an event-driven model to manage connection requests, data transmission, and other operations. This document will provide a detailed introduction to the node connection process, the handling mechanism of various communication events, and how data is transmitted between nodes.

## 1. Node Connection Process

### Node Startup

When a node starts, it first creates a UDP listener and binds it to a specified IP address and port. The node uses this listener to receive requests from other nodes.

1. **Create UDP Listener**: Create a listener using `net.ListenUDP` to listen on a specific port.
2. **Set `NetworkID`**: Each node sets a unique `NetworkID` to distinguish different P2P networks.
3. **Start Listening for Connection Requests**: The node enters a listening state, waiting for connection requests from other nodes.

### Joining the Network

After starting and listening on the port, the node sends a `JOIN` request to remote nodes (usually seed nodes) in the network, indicating its desire to join.

1. **Send `JOIN` Request**: The node sends a `JOIN` message to remote seed nodes, informing them of its presence.
2. **Push Current Node Information**: Seed nodes that receive the `JOIN` request return information about other nodes they are already connected to.
3. **Check Maximum Connection Number**: When joining the network, the node checks whether the current number of connections has exceeded the maximum limit. If not, the connection is allowed; otherwise, it is rejected.

### Establishing a Connection

Connections between nodes are completed through `CONNECTREQUEST` and `CONNECT` messages. Data transmission can only begin after the connection is established.

1. **Send `CONNECTREQUEST` Request**: The node requests to establish a connection with another node.
2. **Target Node Responds with `CONNECT`**: The target node confirms the connection request and returns a `CONNECT` message.
3. **Confirm Connection Success**: After both parties confirm, the connection is marked as successful, and data transmission begins.
4. **Data Transmission**: After successfully connecting, the two nodes can directly use the `TRANSPORT` event to send data.

### Data Transmission

After the connection is established, nodes can start transmitting data. Data transmission is carried out through `TRANSPORT` messages, and the system splits large data into multiple small packets for transmission.

1. **Fragment Data**: Large data is split into multiple small packets, each carrying a sequence number (SYN) for the receiver to correctly assemble the data.
2. **Retry Mechanism**: If some data packets are lost, the receiver will cause the sender to transmit the lost packets, and how to handle it is decided by the sender.
3. **Timeout Handling**: If a data packet is not received within a specified time, the system will inform the sender of the timeout, and how to handle it is decided by the sender.
4. **Transmission Mode**: After successfully connecting, the two nodes can directly use the `TRANSPORT` event to send data.

## 2. Event-Driven Mechanism

`Q2P` uses an event-driven model to handle communications between nodes. In the interactions between nodes, each event (such as `JOIN`, `CONNECTREQUEST`, `TRANSPORT`, etc.) triggers corresponding processing logic. Below is a description of common events and their handling processes.

### `JOIN` Event

- **Trigger Condition**: A node sends a `JOIN` request, indicating that it wants to join the network.
- **Processing Logic**: Remote seed nodes return the node information they know and check whether the current number of connections has reached the limit.
- **Connection Management**: If the number of connections has not reached the maximum limit, the node is allowed to join and a connection confirmation message is returned.

### `CONNECTREQUEST` and `CONNECT` Events

- **Trigger Condition**: A node sends a `CONNECTREQUEST` request, attempting to establish a connection with the target node.
- **Processing Logic**: The target node returns a `CONNECT` message, confirming the establishment of the connection.
- **Connection Confirmation**: After both nodes confirm, they enter the data transmission phase.

### `TRANSPORT` Event

- **Trigger Condition**: The `TRANSPORT` event is triggered when a node needs to send data.
- **Processing Logic**: Data is fragmented into multiple small packets for transmission, and a sequence number (SYN) is added to each data packet.
- **Transmission Control**: The receiver reassembles the data packets according to the sequence number and checks for lost packets. If there are lost packets or timeouts, the receiver will inform the sender through a `TRANSPORT_FAILED` event message.

### `TRANSPORT_FAILED` Event

- **Trigger Condition**: The event is triggered when there are problems such as packet loss or timeout during data transmission.
- **Processing Logic**: The sender receives the event, and the receiver informs the sender of the lost data packets or connection timeout, and how to handle it is decided by the sender.

## 3. Packet Structure

`Q2P` data transmission is carried out through fragmented data packets, and each data packet contains necessary header information, such as `NetworkID`, event type, data length, etc. Below is the format of the data packet:

### Protocol Layer Packet Structure ###

| Field             | Description                           | Length (bytes) |
| ----------------- | ------------------------------------- | --------------- |
| `NetworkID`       | Network identifier                    | 2               |
| `Event`           | Event type (e.g., `JOIN`, `CONNECT`)  | 2               |
| `Data`            | Data part                             | Variable length |

### Protocol Layer Packet Example:

**`JOIN` Event Packet**:

| NetworkID | Event  | Data |
| --------- | ------ | ---- |
| 0x0       | 0x0 (JOIN) |      |
- This event belongs to the protocol layer, and all protocol layer events do not need to be concerned by the package caller

### Transport Layer Packet Structure ###
- When the protocol layer event is `TRANSPORT`, its Data's internal structure is

| Field                          | Description        | Length (bytes) |
| ------------------------------- | ------------------ | --------------- |
| `Transmission HASH`            | Hash of this transmission | 16              |
| `Data length`                  | Length of Body     | 4               |
| `SYN`                           | Packet sequence number | 4               |
| `Body`                         | Body                | Variable length |

**Transport Layer Packet Example**:

| Transmission HASH | Data length | SYN | Body               |
| ----------------- | ----------- | --- | ------------------ |
| af820482....      | 0x1600      | 1   | 0x5, 0x10, 0xff... |
| af820482....      | 0x1600      | 2   | 0x5, 0x10, 0xff... |
| af820482....      | 0x1600      | 3   | 0x5, 0x10, 0xff... |

- A complete Transmission Data is divided into several bodies and added to the corresponding packet. Except for the last body, the length of each body is 484 bytes, and the last body is the remaining byte data (length between 0 and 484).



## 4. Connection Status and Error Handling

During data transmission, if an error occurs (such as timeout, packet loss, etc.), the system will enter the error handling process:

- **Timeout**: If data transmission times out, the system will handle it through the `TRANSPORT_FAILED` event and retry the lost packets.
- **Transmission Failure**: If a data packet transmission fails, the sender will resend the data packet until it succeeds.
- **Maximum Number of Connections**: The maximum number of connections for each node is limited, and new connection requests will be rejected after the limit is exceeded.

## 5. NAT Traversal Implementation

`q2p` uses a node model based on the UDP protocol to support peer-to-peer (P2P) network communication and implements NAT traversal through the following mechanisms:

### Seed Node Role
The `RemoteSeeds` (remote seeds) list in the code is similar to the intermediary server in TURN, acting as a "middleman" role for NAT traversal. When a node joins the network, it sends a `JOIN` request to the seed node, indicating that it wishes to participate in communication.

- **Function Correspondence**:
  - `RemoteSeeds` provide TURN server-like functionality, used to establish initial connections for newly joined nodes.
  - When the `JOIN` event is triggered, seed nodes will communicate with it and help it connect to other nodes in the network.

### Hole Punching Process
In the NAT traversal mechanism of the code library, hole punching is done through `TOUCHREQUEST` and `TOUCH` events:

### Connection Establishment and Confirmation
- New and existing nodes connected to the seed node use the `CONNECT` and `CONNECTED` events respectively to complete the direct connection between the two nodes.

---

## Navigation

Continue reading to learn more about the details of data transmission and fragmentation mechanisms: [**Data Transmission and Fragmentation Mechanism**](05_data_transport_and_fragmentation.md).
