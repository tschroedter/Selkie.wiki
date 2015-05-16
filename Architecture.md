The architecture is quite simple, a few services communicating to each other using RabbitMQ and messages/events. Adding new services become quite easy, just connect the new service to the bus.

![Overview](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Overview.png?raw=true)

Currently Selkie implements the following services:
* Aco Service
* Racetracks Service
* Lines Service
* Monitor Services

![Selkie Services](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Selkie%20Services%20and%20UI.png?raw=true)

Each Service is built on top of:
* EasyNetQ/RabbitMQ 
* Castle Windsor
* Messages/events the services publishes (Common)

![Service](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Service.png?raw=true)
