The following code fragment illustrates how to query the server for the frequency bands supported by all the sensors that are reporting data to this server (See [Getting a Session Token](https://github.com/usnistgov/SpectrumBrowser/wiki/Getting-a-User-Token) for how to get a session token):

        import requests

        .....

        r = requests.post(
            self.url + "/spectrumbrowser/getFrequencyBands/" + sessionToken ,
            verify=False)
    
        freqBands = r.json()["freqRange"]
      
        print freqBands

       ......

This prints the frequency bands supported by the sensors reporting data to the server:

     {u'status': u'OK', u'freqRange': [{u'systemToDetect': u'Radar-SPN43', u'minFreqHz': 
      3450500000, u'maxFreqHz':   3649500000}, {u'systemToDetect': u'LTE', u'minFreqHz': 703967500, u'maxFreqHz':
      714047500}]}
