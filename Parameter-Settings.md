Category: Software Documentation

Connection Settings (Parameters)
===

The following PARAMETERS are defined for the *JennyNet* network layer. They can be set to tailor this software for application specific needs. These parameters can be set either on a layer-global level in the <i>JennyNet</i> class (static references) or individually for each <i>Connection</i>. When set on the global level, a parameter becomes active for all new connections which are created <u>after</u> this setting occurred. Settings on connections may be altered individually thereafter, however, only a reduced set of parameters can effectively be altered when operations on a connection has started. 

The parameters marked with an asterisk can only be modified before the connection is started.

Parameter | Type | Default | Meaning
--------- | ---- | ----    | -----
BASE_THREAD_PRIORITY</font> | int | 5 | priority of the service threads involved in data processing of this layer. This includes threads which deliver received objects to the application or handle outgoing objects handed to the layer.
TRANSMIT_THREAD_PRIORITY</font> | int | 8 | priority of the core data transmission threads dealing with socket communication.
*TRANSMISSION_PARCEL_SIZE</font> | int | 65536 | the transport capacity (bytes) that a single transmission parcel may assume in maximum.
*OBJECT_QUEUE_CAPACITY | int | 200 | capacity of queues handling with user data objects per connection.
*PARCEL_QUEUE_CAPACITY | int | 600 | capacity of queues handling with internal data parcels per connection.
TRANSMISSION_SPEED</font> | int | -1 | Baud setting in bytes per second for limitation of sending and receiving data over the network. -1 stands for no limitation, 0 for imposed transmission silence.
ALIVE_PERIOD</font> | int | 30,000 | time (milliseconds) to define the interval by which ALIVE signals will be sent to the remote station. 0 means that no ALIVE signals will be sent. Minimum of 10,000.
CONFIRM_TIMEOUT</font> | int | 15,000 | time (milliseconds) to wait for a communication confirm of the remote station. Some protocol situations require to wait for a CONFIRM signal from remote; value is the double allowed latency time for a single signal run. 
IDLE_THRESHOLD</font> | int | 0 | amount of bytes exchanged with the remote end per minute (incoming or outgoing) to qualify a connection for BUSY or IDLE status (above or below threshold). 0 for ignore.
SERIALISATION_METHOD</font> | int | 0 | code number for the object serialisation method used. 0 stands for standard. *Currently only Kryo is active and this setting read-only.*
MAX_SERIALISE_SIZE</font> | int | 100 M | maximum object serialisation size. objects leading to a larger serialisation size may cause a closing error in the connection. (Does not affect file transmissions.)
TRANSFER_ROOT_PATH</font> | File | null | root directory for incoming file transmissions. Null implies that received file transmissions will be stored and reflected as temporary files only. (See manual on file transfers!)
TEMP_DIRECTORY</font> | File | TEMP | definition for TEMP directory. File transmissions may be stored in this directory before being made available to the application. Default is System.property "java.io.tmpdir".
*CODING_CHARSET | Charset | UTF-8 | text encoding used layer internal only. Must be identical on both sides of a connection. (Does not affect object serialisation.)

---
<p align="right">[[Home|User Manual]] | [[Prev|Transmission Speed]] | [[Next|Error Codes]] 


