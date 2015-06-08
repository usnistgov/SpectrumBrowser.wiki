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

## Sensor Configuration

Sensors are configured using the Sensor configuration user interface in the Admin portal. When a sensor is configured, the administrator specifies SensorID, SensorKey and the Frequency Bands supported by the sensor. A sensor reads its configuration (except for the SensorKey) from the sensor database, configures itself and starts sending data to the server. Sensors can be set up to support multiple bands and to support "real time" streaming: Here are the restrictions on Sensor configuation:

1. A Streaming Sensor Shall ONLY support a single band.
2. Configuring a Streaming Sensor with multiple bands shall be flagged as a configuration error. The admin gui will disallow such a configuration.
3. A streaming sensor (sensor configured for streaming) may POST data to the band that it monitors ( for example on detecting an exception condition). Such POSTed data will be treated as "Exception Data" and logged separately and will not be used for occupancy computations on that sensor.
4. A single band sensor may either post or stream data. If not configured for streaming, then its normal mode of operation will be to POST data and any streamed data will be rejected.
5. Multi band sensors SHALL ONLY POST data. Data POSTed by such multi-band sensors will be used for aggregate occupancy computations. Data streamed by such sensors will be rejected.

## Federated Peer Configuration
## Account Management
## Session Management
## System resource utilzation and service liveness




