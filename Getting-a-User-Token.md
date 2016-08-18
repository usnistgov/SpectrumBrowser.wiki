If the server does not support authentication, here is how you get a session Token from the server (used for interactions with the server):

     import requests

     host=MSOD_WEB_HOST

     url = "https://" + str(host) + ":" + str(443)
     r = requests.post(url + "/spectrumbrowser/isAuthenticationRequired", verify=False)
     jsonresp = r.json()

If the server does support authentication, here is how you can authenticate with the server and get a session Token from the server


