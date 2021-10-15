The Main function will receive as arguments the sessionId of the original driver and the url of selenium to create the driver and then continue the test.
It will also receive as arguments the xpath, input data and tertiary data from NTX.

To create the own NTX keyword:

1 - Import the selenium-server-standalone-3.141.59.jar library to the project.

2 - Write your own step in Main class to use as external keyword in NTX.

3 - Return "Passed" if the step passed or "Failed" if the step failed.

4 - Export code to a JAR file and fill the "Secondary Data" field in NTX with the path to the jar.
