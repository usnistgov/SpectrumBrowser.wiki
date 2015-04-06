## Streaming Server Architecture

The following diagram shows how Streaming is implemented in our system. The Streaming Server runs as a separate process and handles inbound connections from sensors with Streaming enabled (such as LTE sensors). Such sensors continuously monitor the spectrum over a band of frequencies and periodically send a power spectrum vector (typically once every milisecond) which is obtained by computing a FFT over the band and binning the result into a vector of bins. The number of bins is determined by the number of resource blocks for the band being monitored. The Streaming Server does the following processing with the inbound data for presentation to a web browser:

1. Gather the data into an aggregated vector with a pre-defined aggregation window size (defined as a time interval) that is selectable when the sensor is configered. 
2. Apply an aggregation filter on the aggregated data (we have two filters defined - MEAN and MAX_HOLD).
3. Write the aggregated vector into a memory cache.

The moving spectrogram in the web browser is entirely driven by server push. This is implemented as follows: The web browser keeps a persistent connection to the web server via a web socket. The Web Server services this connection by writing the aggregated spectrum out to the web socket at periodic intervals. In order to do so, the Web Server looks in the memory cache that it shares with the Streaming Server for updates. Only a single aggregated spectrum is maintained in the cache for a given sensor. 

At periodic intervals (configurable via the administrator interface), the Streaming server captures a spectrogram and deposits it into the Spectrum Database for static analysis.

Finally, the streaming server keeps track of an occupancy vector. An occupancy vector is a binary vector which is computed by comparing each power value in the power vector to a threshold that is defined in the sensor configuration. Each time the occupancy vector changes, the streaming server publishes a new occupancy vector to an occupancy alert server, which, in turn, notifies subscribed external clients of occupancy changes. 



![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/system-arch/MSOD-Streaming-Arch.png)

## Performance 

### Scaling with background load

![](https://github.com/usnistgov/SpectrumBrowser/blob/master/flask/unit-tests/timing.png)