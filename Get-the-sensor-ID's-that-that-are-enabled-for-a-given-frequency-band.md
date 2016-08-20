A frequency band is specified by the triple <BandName, minFrequencyHz, maxFrequencyHz>. Example: Get the sensor IDs that are sending data for a given frequency band <Radar-SPN43, 340500000, 3649500000>

      url = "https://" + MSOD_WEB_HOST
      r = requests.post(
            url + "/spectrumbrowser/getSensorsByFrequencyBand/Radar-SPN43/3450500000/3649500000/" + 
                 sessionToken , verify=False)

Returns the following 

     {u'status': u'OK', u'sensorIds': [u'SensorSim1', u'NorfolkTest', u'RadarSensorSim2']}
