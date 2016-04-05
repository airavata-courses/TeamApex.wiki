#### Schema for Metadata System

![](https://www.dropbox.com/s/8ca7xjyaxk7jsc7/model.png?raw=1)

## Information Management System

When a maven build is run, the database is pre-populated with initial data like users(admin) with roles, machine details, application details- GROMMACS,etc.
### User Registration
The main page has a user registration button where the user can add a username and password. Once a user is registered, it is stored in the "User" table.

### Login
To login, enter the "username" and "password", which would authenticate against the "user" and "roles" in the database.

### Submitting a job
When a job is submitted to a machine(Karst/ Big Red 2) and a response is received, it populates the "Experiment" table. The "jobid" is taken from the response and all other details populated in the experiment table are inputed by the user from the UI during job submission.

### Monitor a job
When a request to monitor a job is submitted, the gateway first queries on the machine using "qstat". Once a response is received, the status in the "Experiment" table is updated to the latest and user sees the latest status in the UI.

### Cancel a job
When a request to cancel a job is submitted, the gateway sends a "qdel" request to the appropriate machine. This record is updated in the database when a refresh/ monitor request is submitted by the user.

### Listing experiments
To list experiments, the "experiment" table is queried and the data is displayed in the UI.