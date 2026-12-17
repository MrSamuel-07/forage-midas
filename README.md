# Midas — Advanced Software Engineering Forage

A learning repository for the **JPMorgan Chase Advanced Software Engineering Forage** program. It contains a Java 17 Maven project scaffold and starter code for the Midas exercise.

## What’s here

- Spring Boot application entry point and Maven wrapper
- Transaction and balance domain types
- User record and repository scaffolding
- Supporting services and exercise assets under `services/`

This repository is a learning project, not a production banking or payment system. Follow the Forage task instructions as you work through the exercise; do not use real financial or customer data.

## Project status

The checked-in `pom.xml` currently declares the Spring Boot parent but no application dependencies. Complete or restore the dependencies required by the exercise before expecting Maven compile or test commands to succeed.

## Requirements

- JDK 17
- Maven (or the included `mvnw` / `mvnw.cmd` wrapper)

Source code is under `src/main/java/`; tests and support files are under `src/test/`.