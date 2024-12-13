# Module Features and Logic

---

## 1. Configuration Management Module

The `config.go` file is mainly used to define the global configuration of the system, including the maximum number of connections, etc. It provides a configuration function `Set_connection_num()` to allow developers to flexibly adjust the system's connection limit.

### Feature Description
- **`connection_num`**: Maximum number of connections, limiting the number of nodes that can connect at the same time.
- **`Set_connection_num(num int)`**: Set the maximum number of connections.

### Logic
- When the system starts, `config.go` provides a default maximum number of connections (32), but it can be dynamically adjusted through `Set_connection_num()`.
- When handling connections, the `connection_num` is used to determine whether the current number of connections has reached the limit, thereby deciding whether to connect to new nodes.

---

## 2. Event Definition Module

The `event.go` file defines common event types in the network. These events are the basis for communication between nodes and are used to represent different network events.

### Network Event Type Description
#### Protocol Layer
- **`JOIN`**: When a node requests to join the network, the current node, as a seed node, will send a TOUCHREQUEST message to the already connected nodes to help the new node punch holes.
- **`TOUCHREQUEST`**: When a node requests to establish a connection, the seed node will send the UDP address of the target node, and the current node will then punch holes to that address and send a TOUCHED message to confirm to the seed node.
- **`TOUCH`**: This protocol mainly helps new nodes punch holes to establish connections through seed nodes, although the first punch hole may not receive a confirmation message due to route interception.
- **`TOUCHED`**: When a node receives a TOUCHED event, it will send a CONNECTREQUEST message to the punching target node to request a connection to the punching node.
- **`CONNECTREQUEST`**: After receiving the network event, the current node learns that the punching node has opened a port, and then it should send a CONNECT message to the punching node to establish a connection.
- **`CONNECT`**: When the punching node receives the connection request from the target node, it will reply with a CONNECTED message and add the target node to the connected list.
- **`CONNECTED`**: After receiving the CONNECTED message, the node will add the other party node to the connected list.

#### Transport Layer
- **`OPTIONS`**
- **`OPTIONSFEEDBACK`**: OPTIONS feedback
- **`TRANSPORT`**: Node starts data transmission.
- **`TRANSPORT_FAILED`**: Data transmission failed.
  

### Logic
- These event constants are used to identify different network events between nodes. When handling each event, the system will call the corresponding function to perform specific operations.

---

## 3. Node Management Module

The `peer.go` file defines the `Peer_T` structure and connection management methods with other nodes. Each node is represented by the `Peer_T` type and can handle various network requests.

### Core Features
- **Node Structure**: `Peer_T` contains the IP address, port, seed node list, network ID, UDP connection object, packet loss check feedback time, timeout, transmission completion callback function, and error feedback callback function of the node.
- **Node Connection**: The `*Peer_T.Run` function starts the node and listens for connection requests.
- **Data Sending and Receiving**: The `*Peer_T.Transport` function sends complete data.
                The `*Peer_T.TransportAPacket` function sends a single data packet.

### Logic
- **Create and Start Node**: When a node starts, it creates a UDP listener and begins listening for requests from other nodes. The node uses the event type to determine how to handle the received data.
- **Event-driven**: Each network event (such as `JOIN`, `TOUCHREQUEST`) is handled by different methods. These methods include `join()`, `TouchRequest()`, `ConnectRequest()`, etc.
- **Callback Mechanism**: During data sending and receiving, the node triggers the corresponding callback function to handle the data according to the received data.

---

## 4. Test Module

The `q2p_test.go` file is used to test the entire P2P network communication process, simulate the connection and data transmission process between nodes, and ensure the normal operation of the system.

### Core Features
- **Test Connection**: Simulate the connection request between two nodes and verify whether the connection is successful.
- **Data Transmission Test**: Simulate the sending and receiving of data and verify whether the data is transmitted as expected.

### Logic
- **Event Simulation**: Through test functions such as `TestQ2P()` and `TestTransport()`, simulate different events (such as node connection, data transmission) and verify the system's response.
- **Callback Verification**: Verify the correctness of the data through callback functions to ensure that the data transmission is error-free.

---

## Summary

The `Q2P` system consists of multiple modules, and the module functions include connection management, data transmission, error handling, etc. The modules efficiently cooperate with each other through event-driven and callback mechanisms, ensuring the reliability and flexibility of the system.

---

## Navigation

Continue reading to learn more about the details of system modules and feature logic: [**Connection and Communication Process**](04_connection_and_communication.md).
