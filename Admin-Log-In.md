Here is how you can get a session token to interact with the server as an administrator. The returned token is used as a session ID for subsequent interactions with the server.

        import json 
        import requests


        params["emailAddress"] = "admin@nist.gov"
        params["password"] = "Administrator12!"
        params["privilege"] = "admin"

        webPort = "8443"
        host = MSOD_WEB_HOST
        r = requests.post(
            "https://" + host + ":" + webPort + "/admin/authenticate",
            data=json.dumps(params),
            verify=False)
        resp = r.json()
        token = resp["sessionId"]