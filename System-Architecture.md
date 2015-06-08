A deployed system will have the server components illustrated in the diagram below:

![](https://github.com/usnistgov/SpectrumBrowser/blob/master/documents/system-arch/MSOD-Deployment-Diagram.png)

The processing of requests is as follows:

Requests arrive from the Network via the NGINX web server and are redirected to a load balancer called Gunicorn. Gunicorn sends the request off to one of several Flask worker processes. The main job of the server is done by the flask worker processes. The flask worker processes access the spectrum data and metadata stored in the MongoDb data store. Additionally, the flask worker processes can share ephemeral state using a memory cache. When a request arrives, Flask will use the URI of the request to direct the request to a python method, which then processes the request and returns a response (see src/flaskr.py). 


