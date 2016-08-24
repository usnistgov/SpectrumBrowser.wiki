

Get the timestamp for the last acquistion of a sensor:

     sensorId = "RadarSensorSim2"
     url = "https://spectrum.nist.gov/spectrumbrowser/getLastSensorAcquisitionTimeStamp/" + sensorId + "/" + sessionToken

This returns 

     {"status": "OK", u'aquisitionTimeStamp': 1470034801}
     