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

# Technical Specification
## Overall Architecture Diagram
![Architecture Diagram](https://raw.githubusercontent.com/vascosoares/paymentgateway/master/paymentgateway.png)

## PaymentGatewayApi project
The Payment Gateway Api project acts as proxy for the exterior.  
It receives the incoming requests from marchants and validates the requests acting as a first guard of the backend service.  
It checks for authorization and authentication too see if the merchant is valid and also perform infrastructure validations so it's protected from harmful attacks.
It shall not implement business relative validations.  
It assures that the message sent to backend is valid.  
Is uses some sort of queue to easily escalate the backend. In this case RabbitMq is used.

## PaymentApi project
The Payment Api project is the backend service that implements all the business logic.  
It should pick incoming messages from a queue.  

# Project Explanation
