# gRPC Spring Boot Demo

This project demonstrates a simple gRPC server and client using Spring Boot.

## Structure

- **src/main/proto/hello.proto**: Defines the gRPC service and messages.
- **HelloServiceImpl.java**: The server-side implementation of the service.
- **GrpcClientController.java**: A REST controller that acts as a client to the gRPC service.

## Prerequisites

- Java 17+
- Maven

## How to Run

1. Build the project:
   ```bash
   mvn clean install
   ```
2. Run the application:
   ```bash
   mvn spring-boot:run
   ```

## How to Test

Once the application is running (Tomcat on 8080, gRPC Server on 9090):

1. Open your browser or use curl to trigger the gRPC call via the REST endpoint:
   ```bash
   curl "http://localhost:8080/sayHello?name=Developer"
   ```
2. You should see the response:
   ```
   Hello, Developer
   ```
