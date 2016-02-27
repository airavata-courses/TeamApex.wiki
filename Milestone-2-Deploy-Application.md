# Team Apex - Remote Job Runner
_Team Members:_
* _Gourav Shenoy_
* _Mangirish Wagle_
* _Erika Dsouza_

## Instructions Manual
The application has been programmed to submit jobs on any remote cluster (eg: Karst), and monitor them. It has been further extended with REST APIs to basic job submission and monitoring operations on remote cluster. Below you will find a complete step-by-step guide to install the application and to get up and running.

### Prerequisites
* Oracle J2SE 1.7
* Apache Maven 3.3.9

### Tools used
* Apache Wink for REST.
* JAXB for Request/ Response marshalling.

### Installation Method: Installing from Source

__Step 1:__ Clone the repository from GitHub

```cmd
$ git clone https://github.com/airavata-courses/TeamApex.git -b milestone-1

$ cd Science_Gateway_Apex
```

__Step 2:__ Update the properties file

* Navigate to the _src/main/resources_ folder

	```cmd
	$ cd src/main/resources
	```

* Update the _config.properties_ file with the following details:
	
	__NOTE:__ For Windows, the directory path separator is double-backslash ('\\\\').
	
	* loginUser - Username to login to remote machine (Karst).
	* loginKey - Path to private key file on local machine.
	* knownHosts - Path to known_hosts file on local machine.
	* passPhrase - Passphrase for private key file.
	
	* destFileEmail - Path on the __REMOTE__ (Karst) machine, where script will be copied.
	* destFileEmailProp - Path on the __REMOTE__ (Karst) machine, where script will be copied.
	
	* tempJobScript - Path on the __LOCAL__ machine, where the script will be created.
	* destJobScript - Path on the __REMOTE__ machine, where the script will be copied.

* Navigate to _src/main/resources/scripts/karst_ directory and update the _sendemail.properties_ file with following details:
	
	* mailfrom - (Optional) - Email id of sender
	* mailto - (Required) - Email id where notifications would be sent (__Note:__ Currently supports IU email ID only).
	
__Step 3:__ Run the _maven_ build

* Navigate to the build project directory - _SGA_Build_

* Build projects using maven as follows:

	```cmd
	$ mvn -e clean install
	```
  Maven log should report a build success for all the component projects:

        [INFO] Reactor Summary:
        [INFO] 
        [INFO] ScienceGatewayApex ................................. SUCCESS [  7.855 s]
        [INFO] SGA_Apex_REST_API_WAR .............................. SUCCESS [  2.528 s]
        [INFO] ScienceGatewayApexClient ........................... SUCCESS [  1.389 s]
        [INFO] SGA_Build .......................................... SUCCESS [  0.017 s]
        [INFO] ------------------------------------------------------------------------
        [INFO] BUILD SUCCESS
        [INFO] ------------------------------------------------------------------------

* Next change directory to SGA_Apex_REST_API_WAR project's directory and host the application on the jetty server:

	```cmd
	$ mvn jetty:run
        ...
        ...
        [INFO] Started ServerConnector@1256261b{HTTP/1.1}{0.0.0.0:8080}
        [INFO] Started @6188ms
        [INFO] Started Jetty Server
        [INFO] Starting scanner at interval of 10 seconds.
	```
  The application is now hosted and the REST APIs are ready to be consumed. 


