Architecture is build with Microservice approach in mind. Each service follows [Uncle Bob's Clean Architecture principles](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

![](img/focus-architecture.png)

## Messaging

For messaging across microservices we are using [RabbitMQ](https://www.rabbitmq.com/).


|      Publisher     |      Consumer      |       Queue      |              Route            | 
| -------------------|--------------------|------------------|------------------------------ |
| New Day Emitter    | Report Scheduler   | newday.schedule  | focus.events.newday.schedule  |
| Report Scheduler   | Report Constructor | report.construct | focus.events.report.construct |
| Report Constructor | Report Processor   | report.process   | focus.events.report.process   |
