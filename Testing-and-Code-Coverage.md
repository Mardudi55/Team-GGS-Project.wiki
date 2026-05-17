## Overview

To ensure reliability and maintainability of the application, automated unit testing and code coverage analysis mechanisms were integrated into the development workflow.

The testing environment focuses primarily on validating the correctness of the Business Logic Layer and the Access Layer, which contain the core analytical and blockchain communication functionality of the system.

## Testing Frameworks

The project utilizes the following testing technologies:

* JUnit
* Mockito

JUnit was used to implement automated unit tests validating:

* transaction processing,
* blockchain data aggregation,
* statistical calculations,
* validation mechanisms,
* access layer functionality.

Mockito was integrated to isolate dependencies and create mock objects during test execution. This approach allows individual components to be tested independently from external systems such as Ethereum RPC nodes.

The test package structure mirrors the structure of the production codebase, improving readability and maintainability of the testing environment.

## JaCoCo Integration

JaCoCo was integrated into the Maven build lifecycle using the jacoco-maven-plugin.

The plugin automatically:

* instruments application classes during test execution,
* generates code coverage reports,
* verifies minimum coverage thresholds during the build process.

Coverage reports are generated automatically during the Maven test phase.

## Coverage Configuration

The coverage verification process was configured to analyze selected application layers only:

* BusinessLogicLayer
* AccessLayer

These packages contain the most critical components of the application, including:

* blockchain communication mechanisms,
* transaction validation,
* data filtering,
* statistics aggregation,
* Ethereum value calculations.

Coverage validation was configured at the package level (PACKAGE) using instruction coverage metrics (INSTRUCTION COVERAGE).

A minimum required instruction coverage threshold of 75% was defined for every analyzed package.

This configuration ensures that core business functionality remains properly tested while excluding non-critical external or framework-related classes from verification.

## Tested Components

The implemented tests cover functionality related to:

* processing Ethereum transaction data,
* validating transaction integrity,
* filtering invalid blockchain records,
* calculating total transferred Ethereum value,
* calculating average gas usage,
* blockchain node connection handling,
* business report generation.

Particular focus was placed on validating the correctness of statistical calculations implemented in the StatisticsCalculator and orchestration logic handled by the BlockProcessor.

## Build Integration

The testing and coverage verification process is fully integrated into the Maven build lifecycle.

The project utilizes:

* maven-surefire-plugin for automated test execution,
* jacoco-maven-plugin for coverage analysis and verification.

As a result, code coverage requirements are validated automatically during project builds, improving overall software quality and reducing the likelihood of introducing untested functionality into the application.