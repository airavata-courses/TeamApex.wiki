### Following are the steps to setup the Micro- Services.

* Make sure you have the [Milestone 5 setup](https://github.com/airavata-courses/TeamApex/blob/milestone-5/README-Milestone-5.md) in place.
* Trigger a Travis Build and Deployment by making a sample change to TryEditDeploy.txt.
* Travis build runs a maven build and then calls the Amazon CodeDeploy. Monitor the deployment on AWS using [steps to test CI/ CD](https://github.com/airavata-courses/TeamApex/wiki/Milestone-5-Testing-Continuous-Integration-and-Deployment)
* Add the following host entry in the system host file (Typically /etc/hosts on OSX and Linux and C:\Windows\System32\drivers\etc\hosts on windows.)
```cmd
<EC2 Instance IP>   apex-api-host 
```
Example:
```cmd
52.24.40.94         apex-api-host
```
* The UI Microservice and the API microservice currently get deployed on the same EC2 instance as two different services running on different ports. UI runs on 8081 and API runs on 8080.
* Access the application using the following URL in your browser:-
```cmd
http://<EC2 Instance IP>:8081/SGA_Apex/
```
Example:
```cmd
http://52.24.40.94:8081/SGA_Apex/
```
