The sensor sends a System message before it reports its location and Data. The following code fragment illustrates how to get the last System message sent by the sensor:

     sensorId = RadarSensorSim2
     url = "https://spectrum.nist.gov/spectrumbrowser/getLastSystemMessage/" +  sensorId + "/" + sessionToken

     r = requests.post(url, verify=False)
     jsonresp = r.json()
     print json

