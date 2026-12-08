# TodoApp

A Kotlin web application project built with Spring Boot. Its Gradle configuration brings together Spring MVC, Thymeleaf and Spring Data JPA, with MariaDB as the configured JDBC database driver.

## Technology stack

- Kotlin
- Spring Boot
- Spring MVC
- Thymeleaf
- Spring Data JPA / Hibernate
- MariaDB JDBC driver
- Gradle

## Prerequisites

- JDK 25
- Git
- A MariaDB server for database-backed application features

## Getting started

Clone the repository:

```bash
git clone https://github.com/Nathanan07/TodoApp.git
cd TodoApp
```

Start the application:

```bash
./gradlew bootRun
```

On Windows:

```powershell
.\gradlew.bat bootRun
```

Build the project and run its tests:

```bash
./gradlew build
./gradlew test
```

## Configuration

Review `src/main/resources/application.properties` and configure the database URL, username and password for your local MariaDB instance. Keep credentials out of version control; use environment variables or a local untracked configuration file for secrets.

## Project structure

- `src/main/kotlin` — Kotlin application source
- `src/main/resources` — Spring configuration, static files and Thymeleaf templates
- `src/test` — test source
- `build.gradle.kts` — Gradle plugins and dependencies
- `gradlew` / `gradlew.bat` — Gradle wrapper scripts

## Status

This repository is a development project. Refer to the application source for the exact task-management functionality currently implemented.

## Author

[Nathanan07](https://github.com/Nathanan07)
