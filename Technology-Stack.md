## Overview

The application was developed using Java and follows a layered architecture separating blockchain communication, business processing, reporting, and domain models into independent modules. This architectural approach improves maintainability, scalability, and separation of concerns across the system.

The project integrates Ethereum blockchain communication mechanisms, automated testing tools, structured logging systems, and code quality analysis utilities.


## 1. Java 11+

Java was selected as the primary programming language due to its platform independence, mature ecosystem, strong object-oriented programming support, and extensive tooling available for backend application development.

The application utilizes modern Java features such as:

* Stream API for declarative collection processing,
* BigDecimal for precise financial calculations,
* object-oriented modular architecture,
* immutable-style data processing patterns.

Java was also chosen because of its compatibility with blockchain integration libraries and testing frameworks used throughout the project.


## 2. Maven

Apache Maven was used for dependency management, project building, automated testing, and plugin integration.

Maven simplifies:

* library management,
* build automation,
* test execution,
* packaging,
* plugin configuration.

The project additionally utilizes:

* maven-surefire-plugin for automated unit test execution,
* maven-shade-plugin for generating an executable JAR containing all required dependencies,
* jacoco-maven-plugin for code coverage analysis.


## 3. Web3j

Web3j was integrated to enable communication with Ethereum blockchain nodes using the JSON-RPC protocol.

The blockchain communication layer is encapsulated within the AccessLayer package, particularly through the Web3jClient component responsible for:

* establishing RPC connections,
* retrieving blockchain data,
* fetching block and transaction information,
* monitoring node availability.

This abstraction isolates Ethereum-specific communication logic from the business processing layer and improves modularity of the application architecture.

## 4. SLF4J and Logback

SLF4J was used as the application logging abstraction layer, while Logback served as the concrete logging implementation.

The logging subsystem enables:

* runtime diagnostics,
* event tracing,
* application monitoring,
* error reporting,
* structured console logging.

Additionally, the project implements custom log formatting through the LogLevelColorConverter component to improve readability of console output during runtime monitoring and debugging.


## 5. JUnit and Mockito

The testing environment was implemented using:

* JUnit
* Mockito

JUnit was used to implement unit tests validating business logic and data processing functionality. Mockito enabled dependency isolation and mock object creation during testing.

The test structure mirrors the production package structure, improving maintainability and consistency of the testing environment.


## 6. JaCoCo

JaCoCo was integrated with the Maven build lifecycle to analyze unit test coverage and verify testing quality.

The tool automatically generates coverage reports and validates minimum coverage thresholds for selected application packages. This approach improves code reliability and supports maintainability of critical business logic components.