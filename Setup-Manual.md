JennyNet Setup Strategies
--------
JennyNet is easily set up but a few considerations have to be made in order to make the layer function as to your expectations.

**Basic Workings**

In order to setup the layer, an understanding is required about its basic workings. 

The communication service has two major parts, object transfer and file transfer. Each of these parts require some setup activity before they can be used. 

***File Transfer*** requires for the receiving layer to define a "landing zone" for incoming files. The zone has to be named as a writeable folder in the file-system; it is set as property TRANSFER_ROOT_PATH in a connection's parameters (method *setFileRootDir*). The sending connection has no restrictions to send files.

***Object Transfer*** requires the classes of objects to be transferred to be registered at the sending connection's serialisation device.  Serialisation devices are objects of the *Serialization* interface which are associated to a connection. These objects realise serialisation and de-serialisation of transfer-objects and take on the registrations of their types. The registration can be performed specialising at a particular connection or on a generic level in the *JennyNet* class, where default serialisation devices can be retrieved and used. The default devices are copied into connections when connections are instantiated. Later modifications of default devices will not change existing connections.

**Connection Parameters**



**Application Design**

**Required Attention**

---
<p align="right">[[Home|User Manual]] | [[Prev|Manual Overview]] | [[Next|Client Manual]]