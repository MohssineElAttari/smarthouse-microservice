# Smart House — Spring Cloud microservices

Microservices version of the Smart House back end, split by business capability behind an API gateway.

![Java](https://img.shields.io/badge/Java-17-blue) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.6.7-6DB33F) ![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2021.0.1-6DB33F)

| Service | Role (from its dependencies) |
|---|---|
| `registry-service` | Eureka service registry |
| `gateway-service` | Spring Cloud Gateway, single entry point |
| `configServer-service` | Centralised configuration |
| `device-service` | Devices — JPA, OpenFeign, Resilience4j circuit breaker, AMQP messaging, Sleuth tracing |
| `history-service` | Device history — JPA |
| `notification-service` | Notifications over AMQP |
| `weatherForcast-service` | Weather data through OpenFeign |
| `consumption-service`, `deviceAuthority-service` | Consumption and device permissions |

## The Smart House project

| Repository | Role |
|---|---|
| [smartHousePartieServer](https://github.com/MohssineElAttari/smartHousePartieServer) | Spring Boot REST API (MongoDB, Spring Security) |
| [Smart_House_Angular_final](https://github.com/MohssineElAttari/Smart_House_Angular_final) | Angular web dashboard — [live demo](https://smarthouse.m-elattari.com) |
| [smart-house-Mobile-App-Ionic](https://github.com/MohssineElAttari/smart-house-Mobile-App-Ionic) | Ionic / Angular mobile app |
| [smarthouse-microservice](https://github.com/MohssineElAttari/smarthouse-microservice) | Spring Cloud microservices version |

Case study: [https://m-elattari.com/en/projects/smart-home/](https://m-elattari.com/en/projects/smart-home/)

## Run locally

Start `registry-service` first, then `configServer-service`, `gateway-service` and the business services (`./mvnw spring-boot:run` in each folder).

## Author

**Mohssine Elattari** — Full Stack Java (Spring Boot) & Angular developer, Casablanca.
[Portfolio](https://m-elattari.com/en/) · [LinkedIn](https://www.linkedin.com/in/mohssine-elattari-6b3876231/) · contact@m-elattari.com
