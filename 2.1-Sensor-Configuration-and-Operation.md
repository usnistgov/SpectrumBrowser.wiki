This page documents how sensors are expected to configure themselves. The documentation is intended to guide sensor developers.

A sensor may either be configured manually or by reading its configuration from MSOD. For manual configuration, the sensor is started with whatever parameters it needs and sends appropriate meta-data and data to the server as previously described. 

Automatic configuration is the preferred mode of operation. At a high level, the sequence of steps is as follows:

1. Read the configuration parameters from MSOD by providing the sensor ID and invoking the getSensorConfiguration REST API.
2. Configure the sensor to tune to the centre frequency, sampling rate and data reporting mode (Streaming or POSTing) as specified in the configuration.
3. Report System, Location messages to indicate the location of the sensor and its System parameters. 
4. Start running the sensor and either periodically POST the data or Stream the data via a ssl connection to the server.
5. If the data is POSTed, in each POST sent to the server, the sensor reports the measurement parameters and frequency band that MUST match the values configured at the server. If these do not match, the server will return a HTTP 400 (Bad request) as an HTTP error code. This should signal the sensor to return to step 1 and re-read its configuration.
6. If the data is Streamed to the server and if the sensor configuration is changed at the server, then the server will drop the server connection to the sensor. This should signal the sensor to return to step 1 and re-read its configuration.



