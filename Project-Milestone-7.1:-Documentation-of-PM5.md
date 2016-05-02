## Continuous Integration and Delivery

### Continuous Integration and Delivery Evaluation
We evaluated the following:
* **Jenkins**
Jenkins is an open source continuous integration tool written in Java. Jenkins provides continuous integration services for software development. It is a server-based system running in a servlet container such as Apache Tomcat. 

* **Travis CI**
Travis CI is a hosted, distributed continuous integration service used to build and test software projects hosted at GitHub

### Decision Making
Travis CI provides easy integration hooks with Github for performing automated build. Travis also has a very easy to use integration for deployment using Amazon's CodeDeploy service. Hence, we decided to use Travis CI and use Amazon's CodeDeploy service for CD.

### Implementation of CI/CD
* We first need to setup a hook for the github project on https://travis-ci.org/
* Travis CI would build the project and deploy the application WAR on Amazon cloud via CodeDeploy service.
* To do so, it first copies the application binaries on Amazon storage (S3) as a ZIP.
* It then starts the CodeDeploy deployment process which fetches this ZIP from S3 and installs it on an EC2 machine which we setup.

Hit the link to find the step by step process [Setting Up Amazon's CodeDeploy Travis Integration](https://github.com/airavata-courses/TeamApex/wiki/Milestone-5-Guide-to-Setting-Up-Amazon's-CodeDeploy-Travis-Integration)

### Description of files added for CI/CD system.
The following files were added:
* **travis.yml** => Configuration file for github
* **appspec.yml** => Configuration file for applications code deploy service

Scripts used by CodeDeploy during deployment lifecycle stages
* **SGA_Apex_REST_API_WAR/src/main/resources/scripts/before-install.sh** => It installs all pre-requisites for the application to run
* **SGA_Apex_REST_API_WAR/src/main/resources/scripts/install.sh** => Script used to install the application
* **SGA_Apex_REST_API_WAR/src/main/resources/scripts/validate-service.sh** => It validates if application is installed successfully

### Team's discussion link
[Discussion Link](https://github.com/airavata-courses/TeamApex/issues/30)