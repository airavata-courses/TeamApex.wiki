### Microservices Description
Microservices are small, independent processes that communicate with each other to form complex applications which utilize language-agnostic APIs. These services are small building blocks, highly decoupled and focused on doing a small task, facilitating a modular approach to system-building.

### Microservice Design Implementation
![](https://www.dropbox.com/s/fbi10053xrplhh2/microservice_archi.png?raw=1)

* **UI Microservice**: All the user interface is deployed in this project. All form validations are first performed at this microservice, so that user inserts correct input. The UI microservice makes REST calls to the API microservice.

* **API Microservice**: This acts like an interceptor between the UI and middleware, which processes input and makes java calls to the middleware.

* **Middleware Microservice**: This is the heart of the gateway, which intercepts java calls and makes JDBC/ JPA calls and ssh commands to HPC resources to complete the requests.

* **Database Microservice**: This is a separate microservice intercepting calls from the other microservices, and completes the JDBC/ JPA requests by interacting with the sql server on Amazon RDS. 

### Lifecycle of a job submission request
![](https://www.dropbox.com/s/canzwq6lrevolv1/lifecycle%20-%20New%20Page.png?raw=1)