# Spring Boot WebFlux Application

Spring Boot WebFlux Application is a reactive backend project built using Spring Boot WebFlux. This project demonstrates how to build non-blocking and asynchronous REST APIs using the reactive programming model provided by Spring.

## Project Description

This application is designed to showcase reactive programming concepts in Spring using WebFlux. It leverages reactive streams to handle high concurrency with better resource utilization compared to traditional blocking Spring MVC applications. The project follows a clean and maintainable architecture and is suitable for learning or building scalable reactive systems.

## Technologies Used

- Java (Java 21)
- Spring Boot
- Spring WebFlux
- Project Reactor (Mono & Flux)
- Spring Data (Reactive)
- Maven
- REST API
- Lombok
- Postman (API Testing)
- Reactive Database (MongoDB)

## Key Features

- Fully reactive and non-blocking REST API
- Built with Spring Boot WebFlux
- Uses Mono and Flux for reactive streams
- High-performance and scalable architecture
- Clean layered structure (Handler / Service / Repository)
- Easy to test using Postman or other API tools

## Getting Started

### Prerequisites

Make sure the following are installed on your system:
- Java 21 or higher
- Maven
- Reactive-supported database (if required)

### Clone the Repository

git clone https://github.com/adias311/spring-boot-webflux.git  
cd spring-boot-webflux

### Configuration

Update the application configuration file (`application.properties` or `application.yml`) according to your environment and database setup.

Example:

server.port=8080  
spring.application.name=spring-boot-webflux

Adjust database and other configurations as needed.

### Run the Application

mvn clean install  
mvn spring-boot:run

Application will start at:  
http://localhost:8080

## Postman API Collection

The Postman API collection for this project is available in the GitHub repository.

```
Spring Webflux.postman_collection.json
```

Import the provided `.json` Postman collection file into Postman to test all available reactive API endpoints.

## License

This project is open-source and available under the license defined in the repository.
