JennyNet Setup Strategies
--------
JennyNet is easily set up but a few considerations have to be made in order to make the layer function to your expectations.

### Basic Workings

In order to setup the layer, an understanding is required about its basic workings. Communication between the local and the remote layer occurs through "connections" (type `Connection`). A connection is defined by two socket addresses, the local and the remote. A socket address is a host-address and a port number. Multiple connections can be set up in the local layer and they are always a `Client`. In order to establish a connection a client addresses a `Server` as remote partner. When the link between the hosts is made, the remote layer also establishes a connection through the server. The server only creates a connection when a call is made from a client. A connection rendered by a server complies with the `ServerConnection` interface, an extension of `Connection`. Referencing the same host for client and server, and running both client and server in the same program, is all possible.

A connection offers services to an application. The first communication services are sending of objects (instances of serialisable classes) and sending of files. Each of these parts require some setup activity before they can be used. 

***File Transfer*** requires for the receiving layer to define a "landing zone" for incoming files. The zone has to be named as a writeable folder in the file-system; it is set as property TRANSFER_ROOT_PATH in a connection's parameters (`ConnectionParameters.setFileRootDir()`). The sending layer has no restrictions to send files.

***Object Transfer*** requires the classes of objects to be transferred to be registered at the serialisation devices of both involved connections.  Serialisation devices are objects of the *Serialization* interface which are associated to a connection. These objects realise serialisation and de-serialisation of transfer-objects and take on the registrations of their types. The registration can be performed specialising at a particular connection or on a generic level in the `JennyNet` class, where default serialisation devices can be retrieved and used. The default devices are copied into connections when these are instantiated. Later modifications of default devices will not become vaild for existing connections.

### Connection Parameters
Connection-parameters are a tool to fine-tune the behaviour of a `Connection` through setting parameter values or activating special services which the implementation is capable of. Connection-parameter sets are available at different places and abstraction levels. Each connection has its own set of parameters which can be adjusted to special needs. In the beginning, when a connection is initialised, a copy of a current default parameter set is created and placed into the connection. These generic sets are available at 1) `JennyNet` global class, referred to by `Client` and `Server`, and 2) each `Server` instance, referred to by `ServerConnection`. By modifying properties in the generic sets at an early time, the application can avoid to set each individual connection with identical values.

### Application Design
There are design alternatives which should be considered when setting the *JennyNet* layer into use. After choosing on and setting up design alternatives, the application should proceed with setting the global connection-parameters by modifying `JennyNet.getDefaultParameters()` (returning `ConnectionParameters`, initially set to a functioning standard edition). If objects are to be transmitted, the application proceeds to registering the classes used into one or more default serialisation devices. In `JennyNet` there is one default serialisation available per serialisation method. Each default serialisation has a basic set of Java classes already registered.

Design alternatives consist of the following decisions
- whether events from a single connection are received through a listener (`ConnectionListener`) or through polling
- whether an individual output thread is used for each connection or a generic single
- whether a custom serialisation method is to be added
- what serialisation method is the default method
- whether incoming file-transfers are allowed
- whether incoming file-transfers are stored in a generic folder or a special folder for each connection
- Server: whether incoming connections are signaled to the application via `ServerListener` or the `Server.accept()` method (polling)

These decisions are realised via methods of the `JennyNet` static class or in connection-parameters. In case ot the server, the method `Server.setSignalMethod()` is to be used.

### Examples



---
<p align="right">[[Home|User Manual]] | [[Prev|Manual Overview]] | [[Next|Client Manual]]