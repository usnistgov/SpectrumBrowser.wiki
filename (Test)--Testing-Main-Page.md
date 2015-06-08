Types of tests:

1.	[Unit Tests](Unit Tests) – ensure data stored correctly in database, occupancy calculated correctly, displayed data is accurate, etc.
2.	Functional testing – both historical data & live streaming data. Test that we can click through all buttons without error or issue and everything works as intended.
Test system with multiple users logged in simultaneously.
3.	GUI testing All possible GUI inputs and ranges/edges of data, usability, accuracy
Specifically – check for multiple sensors at the same location and with different data types. This is currently broken.  Undergoing revision now.
4.	Testing error conditions – invalid route paths/data, invalid data inputs, invalid sensor data.
Invalid sensor data:  Currently MSOD assumes that the sensor code is trusted. i.e. There are no errors in the json System/Data/Locaton messages that are posted to it.  Without even testing I am confident that this test will break. 
5.	Data zip exports. - large amount of data, email when done vs keep checking if data is ready. Also, user authentication (with email) versus no user authentication (no email).
	Outstanding issue : We need to fix one outstanding issue on github before this can be tested.
6.	Regression tests—with minimum set of tests to adequately cover a particular change. Paths fully documented. Use Ranga’s test tool, turn authentication off, record and play back clicking through the spectrum browser (admin pages not part of this testing). We should run this with each new build. Plan on a build once a week (builds more often than 1 week will overwhelm testers & IT).
7.	Static sensor load tests – CPU, latency, database load/locking, network traffic. 
You can use the regression test tool to generate load for these tests.
8.	Live streaming sensor load tests – CPU, latency, database load/locking, network traffic.
Not ready for testing yet. Live streaming is undergoing some major overhaul. Please use the tests in flask/unit-tests as a starting point.
9.	Admin pages – account management, admin configuration, sensor management.
Should test for valid and invalid inputs as well as combinations of valid and invalid inputs.
10.	Security/login tests – this is on the spectrum browser side - session timeouts, multiple account requests, multiple users logged in, SMTP error, LDAP error, have ITS IT verify meets security requirements.
11.	Federate system tests – data available to both systems, data only available from system 1 to system 2.
12.	Set up one system with login and another without login and federate the two. Make sure that the login enabled system does NOT export any data to the system without login. 
13.	While a user is using the login enabled system. Kill the other one (bring MSOD down) and note any errors with the login enabled system behaviour. 
14.	Smoke tests – common path through the website. Use Selenium to automate. Lower priority since we have Ranga’s regression test tool?
Not sure what Selenium does but possibly could use it to exercise the GUI?
15.	System locking Ideas (implement and test one or all three):
a.	 Logout/delete all active sessions when admin is logged in. Hardware—turn off firewall port.
b.	 Software—lock entire system. Good for garbage collection and backup data and not collect data at the same time—get a ‘system is under maintenance’
Right now the error message is not too descriptive, This needs to be improved. There is no explicit locking. You effectively lock the system when you purge a sensor or garbage collect.
c.	 Software—lock one sensor at a time.
		Again there is no explicit locking. Sensors are effectively locked by disabling them 		manually from the sensor admin page. So the test should be that you “lock” the sensor 		and then try to post data to the sensor. The server will not accept the data from the 		sensor if you do that.
16.	Server off-line for database backup and then brought on-line. What happens to users logged in?
Answer: This situation cannot occur. You cannot do certain administrative actions when users are logged in ( or have active sessions ).
 What happens to data sent during off-line time? Can users make requests for data, move between web pages during backup or will a “system maintenance” page appear?
You get a “Server Error” right now. It is simplistic. Can stand improvement. Need to write up an issue.
17.	Different versions of the transfer spec and allowing other transfer specs
Not supported too well. You can run an upgrade script but it is done manually. Need to discuss whether or not we need an admin page for this.
Testing methods, data initialization, scripts, etc.
Variables:
•	Users (single/multiple at ITS at least, and/or NIST if possible & practical)
•	User authenticated (Authentication Required true/false) – some tests we will set authentication = false.
•	Use https
•	Test multiple browsers (IE, Safari, Chrome, Firefox)
•	Data (stored/historical, stream)
•	Sensor/Database (one, many)
•	Data block (small, large amount of data pushed/pulled out and access of)
Testing tasks:
1. Use regression tests script to create a file of REST commands to play back to test that a new build meets minimum test validation. Set validation = false for this test.
2. Work with Doug to create a Linux and RedHat script to install software automatically, start services, etc. Julie will give Doug her notes for Linux and Bo will give Doug her notes for RedHat.
3. Ensure that ITS IT gets a “Dev” VM established for the MSOD test team which has root access for all testers/developers. 
4. Create a script to automatically load the sysconfig, spectrumdb, and admindb databases with data for testing (and for demo VM).
5. Use the log of REST API commands to create curl scripts to automatically generate data. After reading in historical or stream data, change the sensor key so that we can re-use the data for multiple tests. Use python to parse the results of REST commands to see if the software has the intended behavior.
6. Create test plans and traceability matrix.  
7. Establish a build process, frequency of builds, branch names for internal build versions, demo builds.
