The following code snippet illustrates how to query the server for the sensor configuration of the sensor "rtl-sdr1"

    import json
    
    # This the IP address for your MSOD server
    host = "192.168.11.35"

    sensorId = "rtl-sdr1"
    serverUrlPrefix = "https://" + host

    r = requests.post(self.serverUrlPrefix + "/sensordb/getSensorConfig/" +
                          sensorId,
                          verify=False)
    jsonVal = r.json()
    print json.dumps(jsonVal, indent=4)
    activeBands = jsonVal["sensorConfig"]["thresholds"]

    # Streaming sensor has only one active band. Get this band and print it.
    for band in activeBands.values():
        if band["active"]:
            print "Active Band:"
            print json.dumps(band, indent=4)

