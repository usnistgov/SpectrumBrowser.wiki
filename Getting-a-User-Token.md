If the server does not support authentication, here is how you get a session Token from the server (used for interactions with the server):

     import requests

     host=MSOD_WEB_HOST

     url = "https://" + str(host) + ":" + str(443)
     r = requests.post(url + "/spectrumbrowser/isAuthenticationRequired", verify=False)
     jsonresp = r.json()

If the server does support authentication, the call to isAuthenticationRequired will return a status of "AuthenticationRequired" true. Here is how you can authenticate with the server and get a session Token from the server which is used in subsequent interactions with the server.
 
        import json
        import requests


        params = {}
        params["emailAddress"] = "mranga@nist.gov"
        params["password"] = "TheSystemDesigner12!"
        params["privilege"] = "user"

        host=MSOD_WEB_HOST
        url = "https://" + str(host) + ":" + str(443)
        r = requests.post(
            url + "/spectrumbrowser/authenticate",
            data = json.dumps(params),
            verify=False)
        retval = r.json()
        token = r.json()["sessionId"]



