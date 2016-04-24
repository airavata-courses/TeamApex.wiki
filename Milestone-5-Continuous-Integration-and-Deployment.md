# Team Apex - Milestone 4 User Guide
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
Commit any change to the master/ dev repository. For convenience, we have included a file TryEditDeploy.txt which you may edit and commit. A commit then triggers a travis build.
![](https://www.dropbox.com/s/3dw9p4nzt3u5gkl/travis-build-in-progress.png?raw=1)