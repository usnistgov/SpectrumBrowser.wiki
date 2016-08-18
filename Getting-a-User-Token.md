If the server does not support authentication, here is how you get a session Token from the server (used for interactions with the server):

     import requests

     host=MSOD_WEB_HOST

     url = "https://" + str(host) + ":" + str(443)
     r = requests.post(url + "/spectrumbrowser/isAuthenticationRequired", verify=False)
     jsonresp = r.json()
