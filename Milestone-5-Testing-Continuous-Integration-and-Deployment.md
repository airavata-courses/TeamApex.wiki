# Team Apex - Milestone 5 Testing Continuous Integration and Deployment
_Team Members:_
* _Gourav Shenoy_
* _Mangirish Wagle_
* _Erika Dsouza_

## Implementations
Implemented a fully functional continuous delivery system for the application using travis, AWS CodeDeploy and AWS EC2.
A commit to the git repository triggers a travis build which runs a maven build and in turn triggers a deployment on AWS by running the CodeDeploy to deploy the Application on EC2 instance.

## Prerequisites
* A browser like Google Chrome

## Steps to test continuous deployment

Following is the snapshot highlighting the EC2 instance used by our application (TeamApex-CodeDeploy).
##### Note: The EC2 instance should be in running state for the deployment to run successful.

![](https://www.dropbox.com/s/o7vnnci5x2s7g7z/ec2-instance.png?raw=1)

Commit any change to the master/ dev repository. For convenience, we have included a file TryEditDeploy.txt which you may edit and commit. A commit then triggers a travis build.

You can view our Travis build running (for milestone-5) <a href="https://travis-ci.org/airavata-courses/TeamApex/branches" target="_blank">here</a>

![](https://www.dropbox.com/s/1mxrjcu11sz410h/travis-build-success.png?raw=1)

Once the travis build runs successful, it copies the build artifact to AWS S3 storage, and then AWS CodeDeploy application is triggered to run a deployment.

![](https://www.dropbox.com/s/o6cqlspugni420s/aws-codedeploy-inprogress.png?raw=1)

The Science Gateway application is deployed on EC2 instance and you may view the deployment progress by tracking the events.

![](https://www.dropbox.com/s/1hcrhy7hw87vzso/deployment-events-success.png?raw=1)

Once the deployment runs successfully, you may access the application in your web browser by hitting the URL:
http://\<EC2_instance_public_ip\>:8080/SGA_Apex

![](https://www.dropbox.com/s/a07cbgei6z4g22e/app-login-after-deploy.png?raw=1)