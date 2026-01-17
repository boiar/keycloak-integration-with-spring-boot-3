# Keycloak Integration with Spring Boot 3

This project demonstrates how to secure a **Spring Boot 3** application using **Keycloak**, a powerful open-source **Identity and Access Management (IAM)** solution.
It showcases modern authentication and authorization using **OAuth2 / OpenID** Connect with **JWT-based security**.

## Features
- Single Sign-On (SSO) with OpenID Connect
- Role-Based Access Control (RBAC)
- Fine-grained authorization with Spring Security
- Stateless authentication using JWT
- Keycloak setup via Docker Compose

## Tech Stack
- Java 21+
- Spring Boot 3 
- Spring Security (OAuth2 Resource Server)
- Keycloak 21+
- Maven 
- Docker & Docker Compose

## Prerequisites
Before you begin, make sure you have the following installed:

- Java 21 or higher 
- Maven 
- Docker & Docker Compose


## Getting Started
Follow these steps to run the project locally for development and testing.

---

## Installation

1. Clone the repository:
    ```bash
    git clone git@github.com:boiar/keycloak-integration-with-spring-boot-3.git
    ```
2. Navigate into the project directory:
    ```bash
    cd cd keycloak-integration-with-spring-boot-3
    ```
3. Use Maven to build the project:
    ```bash
    mvn clean install
    ```
4. You can then run the Spring Boot application using:
    ```bash
    mvn spring-boot:run
    ```

## Keycloak Setup

1. Run the docker-compose file:
    ```bash
    docker-compose up -d
    ```
2. Navigate to [Keycloak Admin UI Console](http://localhost:8082 "Keycloak Admin UI Console")
3. Create a new Real and name ut ```Boiar``` or update the ```application.yml``` file and specify your Realm name
4. Create Roles
5. Create Users
6. Assign roles to users

## Notes 
- The application is fully stateless 
- JWT roles are extracted from Keycloak client roles 
- Designed for microservices-friendly architectures

