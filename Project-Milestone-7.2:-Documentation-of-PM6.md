### Microservices Description
Microservices are small, independent processes that communicate with each other to form complex applications which utilize language-agnostic APIs. These services are small building blocks, highly decoupled and focused on doing a small task, facilitating a modular approach to system-building.

### Microservice Design Implementation
![](https://www.dropbox.com/s/fbi10053xrplhh2/microservice_archi.png?raw=1)

* **UI Microservice**: All the user interface is deployed in this project. All form validations are first performed at this microservice, so that user inserts correct input. The UI microservice makes REST calls to the API microservice.

* **API Microservice**: This acts like an interceptor between the UI and middleware, which processes input and redirects java calls to the middleware.