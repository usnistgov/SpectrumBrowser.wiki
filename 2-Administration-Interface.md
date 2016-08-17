The MSOD Admin interface provides a means to configure MSOD services and sensors. The admin interface is accessed using:
   
       https://<host>:<port>/admin

Admin actions always require a login. The initial login is 


        admin@nist.gov with password Administrator12! 


 The following functions are supported by the Admin interface:

- System Configuration.
- Sensor Configuration.
- Federated Peer configuration.
- Account management.
- Session management.
- System resource utilization and service liveness

## System Configuration

The system configuration screen gives system wide settings. The settings and what they do are quite obvious from the descriptions on the screen. The system needs to be configured before it can be operated.

## Sensor Configuration

Sensors are configured using the Sensor configuration user interface in the Admin portal. When a sensor is configured, the administrator specifies SensorID, SensorKey and the Frequency Bands supported by the sensor. A sensor reads its configuration (except for the SensorKey) from the sensor database, configures itself and starts sending data to the server. Sensors can be set up to support multiple bands and to support "real time" streaming: Here are the restrictions on Sensor configuation:

1. A Streaming Sensor Shall ONLY support a single band.
2. Configuring a Streaming Sensor with multiple bands shall be flagged as a configuration error. The admin gui will disallow such a configuration.
3. A streaming sensor (sensor configured for streaming) may POST data to the band that it monitors ( for example on detecting an exception condition). Such POSTed data will be treated as "Exception Data" and logged separately and will not be used for occupancy computations on that sensor.
4. A sensor may either post or stream data. If not configured for streaming, then its normal mode of operation will be to POST data and any streamed data will be rejected. A streaming sensor may post data to only one band (marked "active")

## Federated Peer Configuration

A server may federate with other servers to export meta-data. Servers with login configured do not export any meta-data. A server without login exports meta-data to peer servers. The Federated Peer configuration tab allows you to set up the addresses of the federated peers. Each peer has a server key which is known to its peers. This is used for peer-to

The meta-data exported by a peer consists of summary data - i.e. the sensors hosted by the server, their locations and summary occupancies. The exported meta-data is soft-state (i.e. with a time-to live specified in the Configuration page). The server that receives the meta-data discards it after it is expired.

## Account Management

The Account Management interface allows Administrators to add new users to the system. If the system is password protected, users will be challenged for their password when they attempt to log into the system. If the system is not password protected, only users with administrative privilege will be challenged for password when they try to access the admin portal.

## Session Management

The session management interface allows Administrators to see currently active web sessions and apply a future lock so that new web session creation will be locked after the current sessions expire. Certain operations such as record clean-up and global re-computation of occupancy numbers are best done when there are no users on the system. This facility allows an Administrator to achieve that state before launching such operations.

## System resource utilization and service liveness

These facilities allow the administrator to monitor resource usage and service state. The administrator may, for example, block users from accessing the system by stopping the spectrumbrowser service.




