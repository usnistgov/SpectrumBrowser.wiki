## Streaming Server Architecture

The following diagram shows how Streaming is implemented in our system. The Streaming Server runs as a separate process and handles inbound connections from sensors with Streaming enabled (such as LTE sensors). When a connection from a sensor is received, the Streaming Server, forks a new python interpreter in a separate process to handle the inbound connection and sensor data stream.

A Streaming Sensor continuously monitors the spectrum over a fixed band of frequencies and periodically sends a power spectrum vector (typically once every milisecond) which is obtained by computing a FFT over the band and binning the result into a vector of bins. The number of bins is determined by the number of resource blocks for the band being monitored. The Streaming Server does the following processing with the inbound data for presentation to a web browser:

1. Gather the data into an aggregated vector with a pre-defined aggregation window size (defined as a time interval) that is selectable when the sensor is configered. 
2. Apply an aggregation filter on the aggregated data (we have two filters defined - MEAN and MAX_HOLD).
3. Write the aggregated vector into a memory cache.

The moving spectrogram in the web browser is entirely driven by server push. This is implemented as follows: The web browser keeps a persistent connection to the web server via a web socket. The Web Server services this connection by writing the aggregated spectrum out to the web socket at periodic intervals. In order to do so, the Web Server looks in the memory cache that it shares with the Streaming Server for updates. Only a single aggregated spectrum is maintained in the cache for a given sensor. 

At periodic intervals (configurable via the administrator interface), the Streaming server captures a spectrogram and deposits it into the Spectrum Database for static analysis.

 ![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/testing/MSOD-Streaming-Arch.png)

## Occupancy Alerts

Alerts are delivered using a publish/subscribe interface. An alert subscriber subscribes for changes in spectrum occupancy by subscribing to an occupancy event stream for a sensor of interest. 

The Streaming Server keeps track of a per sensor occupancy vector. An occupancy vector is a binary vector which is computed by comparing each power value in the power vector to a threshold that is defined in the sensor configuration. Each time the occupancy vector changes, the streaming server publishes a new occupancy vector to an occupancy alert server, which, in turn, notifies subscribed external clients of occupancy changes.

The publish/subscribe interface is asynchronous. A client may subscribe to alerts independently of whether the sensor is running at the time the subscription is made. Sensors may be started or stopped without affecting the connection state of the subscription client. A subscription client connects to the occupancy alert server and registers for alerts from a sensor of interest by providing a Sensor ID. It then reads the socket through which it connected. Each time the occupancy changes, the occupancy alert server writes out a new occupancy vector through the client connection. 

Internally, we implement this mechanism using the ZeroMQ messaging library which is used to route occupancy change notifications from the process that reads the sensor data to the occupancy alert server.





## Performance 

The following diagram shows our test setup. The test setup works by generating a number of background streams from load generators that concurrently stream a capture from a file to the server. We mimic a sensor by streaming 56 values every milisecond from the load generator. We then start a test stream which sends out a pulse periodically, at one second intervals, and measures the time for an alert to be delivered for that pulse. Since all timings are done on the same machine, there is no issue with time clock synchronization. 

![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/testing/OccupancyAlert-Tester.png)

The test server is a 4 core 64 bit, intel processor with the following specifications for each core:

    model name	: Intel(R) Xeon(R) CPU E5-2609 v2 @ 2.50GHz
    cpu MHz	: 2500.000
    cache size	: 10240 KB

The amount of physical memory on the server is  8119940 kB.

YYY Mhz clock linux server with XXX Meg. of physical memory. 

### Scaling with background load



Given that we have implemented our system in Python, in order to better utilize server resources, the streaming service (and each of its forked children) and the web services containers each run in their own processes. This separates the web server load and from sensor load and allows the system to scale with the number of cores on the server. Each stream soaks up about 60% of one core. We start seeing degradation beyond 5 concurrrent streams.


![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/testing/test-results/streaming-load-test-timings.png)

The use of Python results in high CPU and memory overhead. We plan to re-write this component using Java or C++ in order to reduce resource utilization and increase performance. 

We ran the tests with the server unloaded (no background streams) and the tester colocated with the server,thus making the network overhead minimal. The alert delivery latency in this case is : Mean latency =  0.00143 s. Std Deviation =  0.000573 s. These measurements give an estimate of the processing overhead on the server when network latency is factored out. 