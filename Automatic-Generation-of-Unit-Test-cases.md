Unit tests may be generated automatically and run as follows 

### Test Case Generation
 
Load a standard data set that you want to test against using populate_db.py

Start gunicorn using 

    sh start-gunicorn-generate-testcases.sh testcases-file.json

Where testcases-file.json is a file name for a file where you want to store the generated test cases. This will set up environment appropriately and start gunicorn. Note that these settings will re-use the session ID and bypass sessionId checking. 

Now exercise the user interface. In the directory flask/unit-tests/ you will find a file called unit-tests.json. This file will contain a bunch of json that describes the URL and the expected output for interactions with the web server. You can now use another tool to run these tests. To do so, proceeed as follows:

### Running previously generated test cases



Restart gunicorn as follows:
    
    sh stop-gunicorn.sh
    sh start-gunicorn-run-testcases.sh

This will restart gunicorn with environment variable settings that disable session ID checking.

Now run the test cases using the testrunner.

    python unit-tests/testrunner.py -f testcases-file.json

To scale the tests to generate a load, you can use:

    python unit-tests/testrunner.py -f testcases-file.json -n xxx

Where xxx is a number that you can use to scale the tests to any number of threads (say 10 to simulate 10 concurrent browser loads).







