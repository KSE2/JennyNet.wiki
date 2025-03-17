Special Services
===
### 1.  Transmission Speed ###


*JennyNet* allows to limit the transmission speed of connections individually per `Connection` or as pre-setting on a global level valid for following new connections. The speed (or "TEMPO") is expressed in Baud values where one symbol is one byte, i.e. in 'bytes per second'. There are special values for 'unlimited' and 'mute' (no transfer). This facility enables the application to apply strategies of communication depending on situations of overload or security concern by reducing transmission speed for all clients, or for particular clients if so wished.

**Setting Practice**

Transmission speed can be set in two ways: either via `ConnectionParameters.setTransmissionSpeed()` or at the connection interface through `Connection.setTempo()`. Abstract-level parameter sets in `Server` and `JennyNet` can be used to define a speed for upcoming connections, while the setting with `setTempo()` does not modify the value in connection-parameters. On the `Server` it is possible to multiplex TEMPO settings to all server-connections with a single command.

    Connection connection;
    ...
    // method 1
    connection.getParameters().setTransmissionSpeed(25000);
    
    // method 2 (does not modify parameters)
    connection.setTempo(25000);
    
    Server server;
    ...
    // we want to rule the connection speed
    server.setTempoPrimacy(true);
    
    // and we set default to 100,000 bps
    server.getParameters().setTransmissionSpeed(100000);
    
    // if we have connections, we can inform them all 
    // (they have no choice with server primacy)
    server.sendTempoToAll(100000);


**Rules and Standards**

The base rules for speed settings of a connection is that a) both sides of the connection assume the same value, and b) both sides own the same authority to perform a change. This is the default behaviour. Conflicts may arise if the two sides apply different policies of tempo settings. Therefore, the server-side is given a superior stance in authority if it activates that feature with `Server.setTempoPrimacy(true)` or on individual connections with `ServerConnection.setTempoFixed(true)`. With this status activated the client-side loses capability to modify transmission speed. (They still can perform speed-settings but they won't become reality.)

For the actual speed-values there are two standard values to be noted: "-1" stands for "no limitation" (or speed setting off) and "0" stands for transmission muted. In the latter state no transmission occurs while affected connections still remain connected (and ALIVE signals in operation). The `Connection` interface may still accept objects for sending until the queues become full. The connection resumes orderly after the zero state is abandoned.

### 2.  ALIVE Signaling ###

ALIVE signals exchanged between communication ends are a traditional method to avoid automatic shutdown of sockets when they had no traffic over a lengthy time. Whether this actually happens depends on the context of the host machines involved. In _JennyNet_ ALIVE signaling can be requested by a connection from its remote end. Whether ALIVE signals are actually received cannot be discriminated in connection's events or states and a connection's operations are not disturbed by the exchange.

By default there are no signals exchanged. Requesting ALIVE signals is performed with `ConnectionParameters.setAlivePeriod(int value)` and a value above zero. The value is the period of signal sending in milliseconds. The layer corrects the argument to minimum and maximum values if required. Value zero switches off ALIVE signals from remote. It has to be noted that requesting ALIVE signals from remote does not imply that such signals are sent by the local layer.

### 3.  IDLE State Event Service ###

The "IDLE-State" is an evaluation property of a connection which, once this service is activated, is automatically set and reported to event-listeners. The state depends on the through-put of data in the connection (incoming or outgoing) and indicates whether an expected amount of bytes per minute has been exchanged. The IDLE-State has two values 'IDLE' and 'BUSY'. When the IDLE-State changes, a special event is dispatched. 

***ConnectionListener***

    void idleChanged (Connection connection, boolean idle, int exchange);
    
    // idle - true == state IDLE, false == state BUSY
    // exchange - measured bytes per minute in control period

This service can be activated with `ConnectionParameters.setIdleThreshold(int threshold)`. A `threshold` greater zero activates, a value zero deactivates the service. The threshold defines the value 'bytes per minute' which is the minimum to qualify for state BUSY. The check-period has a default value but can be modified with a further parameter setting `ConnectionParameters.setIdleCheckPeriod()`.


---
<p align="right">[[Home|User Manual]] | [[Prev|Connections Manual]] | [[Next|Parameter Settings]] 

