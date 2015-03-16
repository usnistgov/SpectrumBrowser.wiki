Unit tests may be generated automatically and run as follows 

### Test Case Generation
 
Load a standard data set that you want to test against using populate_db.py

Edit flask/DebugFlags.py and ensure the following flags are set.

   disableSessionIdCheck = True
   generateTestCase = True

Note that these settings will re-use the session ID and bypass sessionId checking. Restart gunicorn.

Now exercise the user interface. In the directory flask/unit-tests/ you will find a file called unit-tests.json. This file will contain a bunch of json that describes the URL and the expected output for interactions with the web server. You can now use another tool to run these tests. To do so, proceeed as follows:

### Running previously generated test cases

Edit flask/DebugFlags.py and ensure the following flags are set.

   disableSessionIdCheck = True
   generateTestCase = False

Restart gunicorn. Now run the test cases using the testrunner.

  cd flask/unit-tests
  python testrunner.py -f unit-tests.json







