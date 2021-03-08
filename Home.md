Welcome to the paymentgateway wiki!

# Overview

Prototype for a payment gateway, an API based application that will allow a merchant to offer a way for their shoppers to pay for their product.

This project is being made with the help and guidance of the following resources:
* Building Microservices - Designing Fine-Grained System, Sam Newman, O’Reilly (For overall microservices theory)
* API Development - A Practical Guide for Business Implementation Success, Sascha Preibisch, Apress (For practical and architectural approach)
* [Microservice Series - From Zero to Hero](https://www.programmingwithwolfgang.com/microservice-series-from-zero-to-hero/) (For project organization and dependency management)
* [Five Things You Should Know About .NET 5](https://auth0.com/blog/dotnet-5-whats-new/#Aside--Securing-ASP-NET-Core-3-x-with-Auth0) (For authorization and authentication with Auth0)
* [How to Get Started with Docker](https://www.youtube.com/watch?t=1002&v=iqqDU2crIEQ) (For containerization with docker)
* [gRPC](https://grpc.io/) (For other means of communication between microservices or to remote services)
* Also several resources on the web to understand how payments work and what's already provided:
  * [Visa Payments Processing](https://developer.visa.com/capabilities/vpp)
  * [SIBS API MARKET](https://www.sibsapimarket.com/)
  * [Why Use Multiple Payment Gateways?](https://www.spreedly.com/blog/multiple-payment-gateways-advantages)
  * [Card Acquirer vs Payments Processor vs PSP: What is the Difference?](https://ecommpay.com/blog/card-acquirer-vs-processor/)

Although it may not be so obvious, a lot of time was spent on making kestrel working with https and docker. Some newbie mistakes like developing in a windows machine with linux containers and having several kinds of terminals open (guit bash, VS Power Tools, CMD Console, etc) making not so obvious where things were failing or what kind of nomenclature to use for paths in docker-compose files.

## Docker Hub
All solutions for this prototype are automatically published to my docker hub repository [https://hub.docker.com/u/vascosoares](https://hub.docker.com/u/vascosoares)

* docker-compose.yml file on the root of this github repository should download those images and make them run. [Docker client](https://www.docker.com/products/docker-desktop) should be installed in your machine.

* paths should be changed in the docker-compose.yml for a local certificate location in order to https in kestrel server works.

* Also included is a local docker-compose.Build.yml file that builds and launches local code. Paths should also be changed accordigly.

# Technical Specification
## Overall Architecture Diagram
![Architecture Diagram](https://raw.githubusercontent.com/vascosoares/paymentgateway/master/paymentgateway.png)

## PaymentGatewayApi project
* The Payment Gateway Api project acts as proxy for the exterior.  
* It receives the incoming requests from marchants and validates the requests acting as a first guard of the backend service.  
* It checks for authorization and authentication too see if the merchant is valid and also perform infrastructure validations so it's protected from harmful attacks.
* It shall not implement business relative validations although in this case is validating for a valid credit card number with the Luhn algorithm. This avoids to put invalid charge in the backend and in the queue.
* It assures that the message sent to backend is valid.  
* It shal use some sort of queue to easily escalate the backend. In this case RabbitMq is used.

## PaymentApi project
* The Payment Api project is the backend service that implements all the business logic.  
* It should pick incoming messages from a queue.
* (In this example prototype it also exposes a Rest access for testing purposes and for query DB)
* These messages have minimum validation and are redirected for an external service that actually performs the payment.
* Message picked up from the queue is redirected to an external service from the Acquiring Bank.
* External Acquiring Bank service is simulated with a REST mock that simply replies with a new GUI for the payment struct and hides the first 12 numbers from the credit card with Xs.
* When it gets a response from the external service, stores it a local database. It uses the GUID provided and generated from the payment gateway (the one that is sent back to merchant so it can be queried) along with the GUID received from the external Bank. By this way we have a mean to correlate the two operations. Currently prototype uses an in memory database that is always instantiated with the context (should be improved for a static one).
* Ideally an Event should be published with the data stored in the local database so it can be gathered into a reading database (this is particularly useful if we have several instances of the backend picking up messages from the queue. In this case it's not implemented so, the payment gateway queries the service directly.

## What is not done or could be improved

### Logging
* Logging is minimal and was used mostly for tracing messages.
* It's using standard .NET to stdout which it seems to be a good practice.
* It should be gathered from stdout and publish to a central location.
* Size, frequency and other particularities of the system should be used to decide what should logged or gathered centrally (all, only errors, etc)

### Authentication and Authorization
* It was started with a registry in OAuth for clients to get a token to authenticate but is not yet implemented.
* Authorization was not thought yet. Like preventing a merchant to have access to other merchants payments. In this case, payments should be stored with a merchant Id.

### Data Storage
* Currently is only using an in memory database that is instantiated every time a call is made. So, you only can query for hard code Ids like 9f35b48d-cb87-4783-bfdb-21e36012930a
* At least, one persistent local database should be implemented or passing values for a static strucure.

# Projects Organization
