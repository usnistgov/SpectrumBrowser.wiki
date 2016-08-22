Gets a time-stamped list of sensor locations <lat,lon,alt> and band information for the data logged at those locations.

      url = "https://MSOD_WEB_HOST/spectrumbrowser/getSensorLocationInfo/" + sensorId + "/" + sessionToken

Returns the following document

     {u'status': u'OK', u'locations': [{u'Lat': 46.2761, u'Alt': 55, u'Lon': -124.051485, u't': 1438412401, 
       u'bandInfo': {u'Radar-SPN43:3550500000:3649500000': {u'lastMessageTimeStamp': 1439008261,
                     u'firstMessageTimeStamp': 1438412401, 
                     u'maxBandOccupancy': 0.41, 
                     u'occupancySum': 433.86000000000377, 
                     u'minBandOccupancy': 0.0, 
                     u'bandMessageCount': 9933}}}]}

