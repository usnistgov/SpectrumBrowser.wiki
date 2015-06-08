## Unit testing the web API of the system

Unit testing the API of the system does not require you to start up the web browser or gunicorn or the front end web server (NGINX). The API of the system can be entirely tested using the Unix Curl command. Curl allows you to interact with the flask service container directly using HTTP. The following diagram shows a test deployment. If you want to just test the web API from a previously populated Database you do not need to start the sensor. 

![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/testing/test-architecture.png)

Here is an example test session ( all paths are relative to the project root):

  Start the database server (assume it has already been populated):
`
  mongod -dbpath data/db/
`
  Wait till it initializes
 
  Start the web services container:

`
  gunicorn -w 1 -k flask_sockets.worker flaskr:app  -b '0.0.0.0:8000' --debug --log-file - --error-logfile -
`

Note that all debug output will be logged to the console. For debugging purposes, in this example, authentication has been disabled. The session id guest-123 has been hard coded into the code. Let us exercise the API call that gets all the location and system information corresponding to what goes on the first screen.
 
`
   curl -X POST http://localhost:8000/spectrumbrowser/getLocationInfo/guest-123
`

The reply from curl will be directly printed on the screen:


`
  {
  "locationMessages": [
    {
      "Alt": 143.5, 
      "Lat": 39.134374999999999, 
      "Lon": -77.215337000000005, 
      "Mobility": "Stationary", 
      "SensorID": "ECR16W4XS", 
      "SensorKey": "NaN", 
      "TimeZone": "America/New_York", 
      "Type": "Loc", 
      "Ver": "1.0.9", 
      "firstDataMessageId": "53d02b5881769336bd3efc3b", 
      "lastDataMessageId": "53d0384e81769337daa6d157", 
      "objectId": "53d02b5581769336bd3efc34", 
      "sensorFreq": [
        "703967500:714047500", 
        "733960000:744040000", 
        "776967500:787047500", 
        "745960000:756040000"
      ], 
      "t": 1404964924, 
      "tStartLocalTime": 1404950524, 
      "tStartLocalTimeTzName": "EDT", 
      "timeZone": "America/New_York"
    }, ....
  }
`

To automate the testing, we need to pre-load the data with a pre-defined test dataset and test the output to see if we get what we expect. Further, we need to test for error conditions such as data or specific messages not being present in the database.

## Testing Streaming without a sensor

Here are the instructions:

1. Start gunicorn and memcache. You can do this using sh start-gunicorn.sh

2. You can test streaming using 

       python test-streaming-socket.py -data data/gburg/LTE_UL_bc17_ts109_stream_30m.dat

Point your browser to the GUI and navigate to the live sensor stream.

Mail mranga@nist.gov for the ...stream_30m.dat file. It is quite large.

  
   
