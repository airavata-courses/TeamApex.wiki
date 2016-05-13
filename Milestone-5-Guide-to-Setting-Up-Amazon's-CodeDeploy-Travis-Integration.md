# Team Apex - Milestone 5: Guide to Setting Up Amazon's CodeDeploy Travis Integration
_Team Members:_
* _Gourav Shenoy_
* _Mangirish Wagle_
* _Erika Dsouza_

## Summary
This guide provides basic guidelines to setup CodeDeploy service and integrate it with Travis continuous integration. Travis CI after building the project will deploy the application WAR on Amazon cloud via CodeDeploy service. To do so, it first copies the application binaries on Amazon storage (S3) as a ZIP. It then starts the CodeDeploy deployment process which fetches this ZIP from S3 and installs it on an EC2 machine which we setup. The steps are explained below.

## Prerequisites
* A browser like Google Chrome
* An Amazon AWS account

## Steps to setup CodeDeploy and Travis CI integration

__Step 1:__ Create a new user in Amazon IAM for travis.

* Log into [Amazon AWS Console] (https://console.aws.amazon.com) using your AWS credentials. After successful authentication, go to the IAM dashboard by clicking on _Identity & Access Management_ from the landing page.

![](https://www.dropbox.com/s/tcb8zpeazlxhh18/Dashboard_IAM.jpg?raw=1)

* Click on _Users_ from the left hand panel and click on _Create New Users_. Enter the user name as _travis-ci_ and click on _create_. Once the user is created, note the user's __Access Key__ and __Secret Access Key__ as we would need it for further steps.

* Next, go to the Users page and click on _travis-ci_ user. Click on the _Permissions_ tab and assign the following permissions to this user: __*AmazonS3FullAccess*__ & __*AWSCodeDeployFullAccess*__

![](https://www.dropbox.com/s/1oqy7pjt8jr6b7c/User-Permissions.jpg?raw=1)

![](https://www.dropbox.com/s/m0ukfrcow7niyms/Travis_User_Policies.jpg?raw=1)


__Step 2:__ Create a bucket on S3

* From _Services_ dropdown hover over _Storage & Content Delivery_ and select _S3_.

* Next, click on _Create Bucket_. Give the bucket a name, and select region as __*US Standard*__, and _Create_.

![](https://www.dropbox.com/s/0ysrf55zpuvam4o/S3_Create_Bucket.jpg?raw=1)

__Step 3:__ Create roles in IAM for CodeDeploy

* Go to the IAM dashboard and create 2 new roles by clicking on _Roles_ from the left panel. Name the roles __*Apex-CodeDeployRole*__ & __*Apex-EC2CodeDeployRole*__. 

* Assign the __*AWSCodeDeployRole*__ policy to __*Apex-CodeDeployRole*__ role. Similarly, assign the __*AmazonEC2RoleforAWSCodeDeploy*__ policy to __*Apex-EC2CodeDeployRole*__ role.

![](https://www.dropbox.com/s/hekfvlnz2guk25k/IAM_Roles.jpg?raw=1)

__Step 4:__ Create an EC2 instance for CodeDeploy

* Navigate to the EC2 dashboard. From _Services_ dropdown hover over _Compute_ and select _EC2_. Then click on _Launch Instance_.

* Select the __*Amazon Linux*__ AMI for the instance, and __*t2.micro*__ instance type. Rest of the parameters keep default. Click on __Review and Launch__

![](https://www.dropbox.com/s/vsv1yk7e9f6pffi/EC2_CreateInstance.jpg?raw=1)

* Assign the IAM role __*Apex-EC2CodeDeployRole*__ to the instance from under the *Configure Instance* tab.

![](https://www.dropbox.com/s/047gbpgq9ou7ikj/EC2_Instance_Assign_Role.jpg?raw=1)

__Step 5:__ Install & start CodeDeploy agent on machine

* Log into the newly created machine using it's public IP address. You can SSH or use PuTTY on Windows to connect. The username is __*ec2-user*__.

* Once authenticated, execute the following commands as root (switch to root using ```sudo su```).

```cmd
# yum -y update

# yum install -y aws-cli

# cd /home/ec2-user
```

* Next, configure the AWS client. Use your account's _Access Key_ & _Secret Access Key_.

```cmd
# aws configure

# aws s3 cp s3://aws-codedeploy-us-east-1/latest/install . --region us-east-1

# chmod +x ./install

# sed -i "s/sleep(.*)/sleep(10)/" install

# ./install auto
```

* Verify the agent is running.

```cmd
# service codedeploy-agent status
```

* Create a start-up script which will start the codedeploy-agent on boot. Create a _codedeploy-startup.sh_ script in _/etc/init.d_ directory with the following content:

```cmd
#!/bin/bash

echo 'Starting codedeploy-agent'
service codedeploy-agent start
```

__Step 6:__ Create a CodeDeploy application & development group.

* Navigate to the _CodeDeploy_ dashboard. From _Services_ dropdown hover over _Developer Tools_ and select _CodeDeploy_.

![](https://www.dropbox.com/s/cgpqfbr5ldmdhb8/CodeDeploy_Select.jpg?raw=1)

* Create a new application by clicking on _Create New Application_.

![](https://www.dropbox.com/s/7mqh3fqqpnbki2r/CodeDeploy_Create.jpg?raw=1)

* Give an application name say _TestApplication_ & deployment group name _TestApplication_. Add your ec2 instance by selecting the name of the instance in the _Value_ dropdown. For _Service Role ARN_ select __*Apex-CodeDeployRole*__. Click _Create Application_ to save.

![](https://www.dropbox.com/s/7otsowybl0gimhd/CodeDeploy_New.jpg?raw=1)


__Step 7:__ Creating _.travis.yml_ & _appspec.yml_ files.

* Visit your project's travis dashboard. Open up the settings page to create new environment variables.

![](https://www.dropbox.com/s/rh9ymjrdhkyhstr/Travis_Settings.jpg?raw=1)

* Create the following environment variables, and provide the values as per your details. 
__NOTE:__ The __AWS_ACCESS_KEY__ and __AWS_SECRET_KEY__ values are the one obtained from creating the __travis-ci__ user. Basically, this __travis-ci__ user will communicate with Amazon to copy the binaries on S3 and start the CodeDeploy process; hence we need to set that user's credentials here in travis environment.

![](https://www.dropbox.com/s/0nsoiwuq7o0lgaw/Travis_Env_Variables.jpg?raw=1)

* Create a _.travis.yml_ file in your project's github root. The contents of the file can be on our <a href="https://github.com/airavata-courses/TeamApex/blob/dev/.travis.yml" target="_blank">github page</a>.

* Create a _appspec.yml_ file in your project's github root. The contents of the file can be found on our <a href="https://github.com/airavata-courses/TeamApex/blob/dev/appspec.yml" target="_blank">github page</a>.


__Step 8:__ Testing the setup, finally!

* We have a detailed Wiki page that explains how to test the above setup. Visit our wiki on <a href="https://github.com/airavata-courses/TeamApex/wiki/Milestone-5-Testing-Continuous-Integration-and-Deployment" target="_blank">Testing Continous Integration & Deployment</a>.

__*Congratulations, you have now successfully setup CodeDeploy integration with Travis CI. A github commit will start an automated build in Travis and an automated deployment in Amazon cloud*__