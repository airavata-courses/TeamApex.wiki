# Team Apex - Remote Job Runner User Interface
_Team Members:_
* _Gourav Shenoy_
* _Mangirish Wagle_
* _Erika Dsouza_

## UI Guide
This guide provides the details about the User Interface provided by the Web Application to manage jobs on the target clusters.

## Prerequisites
* A browser like Google Chrome
* Web Application deployed as per [Application Deploy Guide](https://github.com/airavata-courses/TeamApex/wiki/Milestone-2-Deploy-Application).

## Functionalities

#### Login
Using your favourite browser, hit the url: [http://localhost:8080/SGA_Apex/sga_login.html](SGA APEX login)

* **username: admin**
* **password: apex123**

![](https://www.dropbox.com/s/erczfdjoxiyzom6/login.png?raw=1)

#### Submit a Job
Once logged in you would be directed to the main page. To submit a GROMACS job fill in the details as indicated in the text box. 
Also, Upload the Portable-Input-Binary-File  and Co-ordinate files. These can be downloaded at [GROMACS files](https://iu.app.box.com/GROMMACS)

![](https://www.dropbox.com/s/gnpr6ec9rgazy49/submit.png?raw=1)

When a job is submitted, you will get the job id if successful.

![](https://www.dropbox.com/s/cgqos75z340vw0r/after_submission.png?raw=1)

It would also re-direct to a monitoring page, which can be refreshed anytime to get latest updates

![](https://www.dropbox.com/s/8illdircn9uu63o/aftersubmission2.png?raw=1)


### Monitor a Job
Once a job is submitted, it can be monitored by inputting the job id.

![](https://www.dropbox.com/s/m8zmwjgl531hf5y/monitor.png?raw=1)

Also note that once a job shows completed, it would also show a "Download Output" button to download job output files.


### Downloading output files
To get the output files like log and error files, give in the job name and click "Download Output"

![](https://www.dropbox.com/s/r3ht141qq10lep4/download.png?raw=1)


### Cancel a Job
A job can be cancelled anytime by feeding in the job id and click "Cancel Job".

![](https://www.dropbox.com/s/1e4k8l0jdm9kchn/cancel.png?raw=1)

