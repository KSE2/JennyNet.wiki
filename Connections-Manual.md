Connections
===

### Procedural Considerations ###
The basic idea of *JennyNet* is to make life of applications using this network-layer as convenient as possible. Therefore the layer is fundamentally multi-threaded. By this design we achieve the following benefits

* sending and receiving are parallel running tasks, and as much as the operating system supports this, can operate parallel on the network socket
* delivery of send-orders to the layer (e.g. send objects) returns immediately independent of ongoing network load while serialisations and actual transmission of data are performed in separate threads

This design relieves the application of a chunk of time related considerations and capitalises on the presence of multiple processors on the computer. One of the points to be observed, however, is that deliveries from the layer to the application (objects and events) occur in a separate thread. Where such a design cannot be handled, it can be easily transformed to application based polling. *JennyNet* offers the class `ConnectionPollService` which takes a connection as argument and collects events to be passed on when the application is prepared to deal with it.

File-transfers, including local writing of data, are always performed in a separate thread for each file. The events concerning file-transfers are also made available via the poll service.

### Object Delivery and Send Priority ###
Object delivery at the receiver occurs in the same order as objects were pushed for sending. However, this is only valid for the same `SendPriority` channel assigned to an object at its sending event. By principle objects are delivered to the user when they are completely received from the network, indiscriminate of their priority setting. However, transmission of data parcels of higher priority is preferred, thus resulting  that the reception order of objects of different priority settings is unpredictable. There are 5 priority levels available, comfortably given as enum `SendPriority`.

If a `ConnectionListener` is used for event reception, the layer  ensures that only one event is reported at a time for a particular connection. An assumption about the identity of the delivering thread should not be made. Furthermore, the default behaviour of the layer is that all events of a LAYER-SIDE are dispatched by a single static thread. (LAYER-SIDE is either CLIENT or SERVER.) However, this behaviour can be changed into a setting where each connection has its own delivery-thread. In this case parallel event digestion can occur in the application code of a LAYER-SIDE.

### Serialisation ###

-- to be done --

<!--### Sending Data ###

[[Sending Objects|Sending Objects]] -- to be done --  
[[Transmitting Files|Transmitting Files]] -- to be done --
-->
### Operation States ###
A connection is always in a single `Connection.ConnectionState` (we also call the operation-states). The operation states are (UNCONNECTED, CONNECTED, SHUTDOWN, CLOSED). A connection starts with UNCONNECTED; its transgression of states is unidirectional and non-cyclic. If CLOSED is reached the connection instance is not usable any more. Of special attention is state SHUTDOWN. This state is entered when a regular `close()` method has been called on the `Connection` interface, or when an error occurs which allows for continuation of transmission. In the SHUTDOWN state, both ends of the connection continue working on their send-orders, transmitting data until all outstanding orders are finished. After both sides are finished, they both enter the CLOSED state. The SHUTDOWN and the CLOSED state are mirrored at the opposite communication point (connection) so that both sides are in the same state. In the SHUTDOWN state the user is restricted to receiving data while sending is prohibited.

### Disconnection ###

A `Connection` is valid for active communication (user interaction) only in operation state CONNECTED. In the regular case disconnection of the socket is performed when all data from send orders have been exchanged and the `close()` command is given on any side of the connection. Disconnection can also occur from technical reasons, e.g network interruption. In this case case the CLOSED state is immediately assumed and an error condition is indicated. 

If the CLOSED state is entered, a `Connection` instance has to be dropped and a new `Client` set up if communication is to be continued. Note that on the server side a connection cannot be reestablished actively as the `Server` can only accepted but not create new connections.

Disconnection is indicated to the user over the `ConnectionListener.closed()` method. The parameters of this method supply information about the type of cause involved ([[Error Codes]]) and, if lucky, a text message. Attempts to issue send-orders at a closed `Connection` are prompted by a `ClosedConnectionException`.

    /** Called when the remote end is no longer connected. 
    * 
    * @param connection <code>Connection</code>  source connection
    * @param cause int code for cause of disconnection if available
    * @param message String message about cause of disconnection if available
    */
    public void closed (Connection connection, int cause, String message);


### Closing Connections ###

Connections can be programmatically closed by any communication side with various methods. `Connection.close()` induces the connection SHUTDOWN state as described earlier. This is a semi-closed state and after all remaining data has been exchanged the connection assumes the CLOSED state. Both states are indicated to the connection-listeners. With `Connection.closeHard()` the connection can be forced to close immediately while indicating an error condition. The SHUTDOWN state is skipped and CLOSED directly assumed.

There are three methods to control the time a connection spends in SHUTDOWN state. With `Connection.closeAndWait(long)` the closing state is induced while the method waits for the given amount of time until CLOSED state is reached. A hard closure of the connection with an error code is performed if the given time is exceeded. The other control methods are `waitForClosed(long)` and `waitForDisconnect(long)`; both of them do not imply the close-command.

---
<p align="right">[[Home|User Manual]] | [[Prev|Server Manual]] | [[Next|Transmission Speed]] 

    
