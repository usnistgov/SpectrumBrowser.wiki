
The following diagram shows how Streaming is implemented in our system. The Streaming server runs as a separate process and handles inbound connections from sensors with Streaming enabled (such as LTE sensors). Such sensors continuously monitor the spectrum over a band of frequencies and periodically send a power spectrum vector (once every milisecond) which is obtained by computing a FFT and binning the result. The Streaming server does the following processing with the inbound data for presentation to a web browser:

1. Gather the data into an aggregated vector with a pre-defined aggregation window size (defined as a time interval) that is selectable when the sensor is configered. 
2. Apply an aggregation filter on the aggregated data (we have two filters defined - MEAN and MAX_HOLD).
3. Write the aggregated vector into a memory cache.

The web browser keeps a persistent connection to the web server via a web socket. The streaming server services this connection by writing the aggregated spectrum out to the web socket. Thus the spectrogram in the web browser is entirely driven by server push.

At periodic intervals (configurable via the administrator interface), the Streaming server captures a spectrogram and deposits it into the Spectrum Database.

Finally, the streaming server keeps track of an occupancy vector. Each time the occupancy vector changes, it publishes a new occupancy vector to an occupancy alert server, which notifies subscribed external clients of occupancy changes. 


![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/system-arch/MSOD-Streaming-Arch.png)