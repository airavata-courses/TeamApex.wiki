### Microservices Description
Microservices are small, independent processes that communicate with each other to form complex applications which utilize language-agnostic APIs. These services are small building blocks, highly decoupled and focused on doing a small task, facilitating a modular approach to system-building.

### Converting monolithic structure into microservices
We had a single monolithic middleware application packaged into a single unit, and so segregating it into various microservices allowed it to be easily deployed as independent units. We identified 4 microservices:
* UI microservice
* API microservice
* Database microservice
* Middleware microservice

### Microservice Design Implementation
![](https://www.dropbox.com/s/fbi10053xrplhh2/microservice_archi.png?raw=1)

* **UI Microservice**: All the user interface is deployed in this project. All form validations are first performed at this microservice, so that user inserts correct input. The UI microservice makes REST calls to the API microservice.

* **API Microservice**: This acts like an interceptor between the UI and middleware, which processes input and makes java calls to the middleware.

* **Middleware Microservice**: This is the heart of the gateway, which intercepts java calls and makes JDBC/ JPA calls and ssh commands to HPC resources to complete the requests.

* **Database Microservice**: This is a separate microservice intercepting calls from the other microservices, and completes the JDBC/ JPA requests by interacting with the sql server on Amazon RDS. 

### Lifecycle of a job submission request
![](https://www.dropbox.com/s/7u8pih8b8ttv3ab/lc.png?raw=1)
The job submission lifecycle is as follows:
* First a user needs to login to use the gateway services. Login is done using the UI microservice. 
* Next, a user is displayed with a host of actions like submit job, view details, cancel job, etc. When a user selects submit job, it is intercepted as a API call which will use the API microservice.
* Next, it will SSH to HPC resources and peform pre-requisites like copying resources.
* Then a job is submitted using Middleware microservices.
* Next, a record is stored into the database using database microservice which will use the Amazon RDS.

### Load Balancing
One way we could have carried out load balancing was using **"HAProxy"** 

HAProxy, which stands for High Availability Proxy, is a popular open source software TCP/HTTP Load Balancer and proxying solution which can be run on Linux, Solaris, and FreeBSD. Its most common use is to improve the performance and reliability of a server environment by distributing the workload across multiple servers (e.g. web, application, database).

Here is a diagram of a simple example of layer 7 load balancing:
![](https://www.dropbox.com/s/ot254elmm44l69u/load_balancing.png?raw=1)

Using application layer load balancer allows the load balancer to forward requests to different backend servers based on the content of the user's request. This mode of load balancing allows you to run multiple web application servers under the same domain and port. 

In this example, if a user requests yourdomain.com/blog, they are forwarded to the blog backend, which is a set of servers that run a blog application. Other requests are forwarded to web-backend, which might be running another application. Both backends use the same database server, in this example.

### Additional microservices to be added
* Logging microservice
* Messaging microservice like RabbitMQ

Challenges faced while adding more microservices are:
* CI/CD gets convoluted
* handling asyncronous messaging
* fault-tolerance 