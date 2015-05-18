#The Architecture

The architecture is quite simple, a few services communicating to each other using RabbitMQ and messages/events. Adding new services become quite easy, just connect the new service to the bus.

![Overview](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Overview.png?raw=true)

##Implemented Services
Currently Selkie implements the following services:

* Aco Service
* Racetracks Service
* Lines Service
* Monitor Services

##Future services and UIs
* Import Lines 
* Export Lines
* UI WPF
* UI Web
* UI Web Api

![Selkie Services](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Selkie%20Services%20and%20UI.png?raw=true)

##Each Service is built on top of:
* EasyNetQ/RabbitMQ 
* Castle Windsor
* Service Common (Messages/Events)

![Service](https://github.com/tschroedter/Selkie/blob/master/Images/Architecture/Service.png?raw=true)
