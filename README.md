# Employee Management System

**Employee, department, and attachment management in Java.** This repository contains a Spring Boot REST backend and a Java EE/JSF administration application, showing both REST-oriented and server-rendered approaches to business software.

[Repository structure](#repository-structure) · [Run the REST backend](#run-the-rest-backend) · [Run the JSF application](#run-the-jsf-application) · [API examples](#api-examples)

## Repository structure

| Module | Stack | Entry points |
| --- | --- | --- |
| [`company/`](company/) | Java 17, Spring Boot 3.5.6, Spring Data JPA, MapStruct, SQL Server JDBC | REST controllers and services |
| [`schoolmangment/`](schoolmangment/) | Java 8 source/target, Java EE 8, JSF, PrimeFaces 15, EJB/JPA, Maven WAR | XHTML pages and managed beans |

The directory name `schoolmangment` is retained exactly as committed. Its current employee managed bean calls EJB session beans, which use a JTA persistence unit. **Starting the REST API alone does not configure the JSF application's database.** Treat these as separate runnable modules with their own persistence setup.

## Features to explore

- Employee listing, creation, updates, and single or selected-record deletion.
- Department administration and employee assignments.
- Employee attachment upload, listing, and removal.
- Administration pages for courses and other school-related entities.
- JSF utilities for exporting business data with OpenPDF and Apache POI.

## Run the REST backend

Prerequisites: Git, JDK **17**, Maven (or the included backend wrapper), and a local SQL Server database with a development-only account.

```bash
git clone https://github.com/omarsaidkamel/Employee-Management-System.git
cd Employee-Management-System/company
```

Configure your own database through Spring environment overrides. The following Bash example prompts for the password without placing it in the command text:

```bash
export SPRING_DATASOURCE_URL='jdbc:sqlserver://localhost:1433;databaseName=employee_demo;encrypt=true;trustServerCertificate=true'
export SPRING_DATASOURCE_USERNAME='employee_demo'
read -r -s -p 'Local database password: ' SPRING_DATASOURCE_PASSWORD
export SPRING_DATASOURCE_PASSWORD
printf '\n'
mvn spring-boot:run
```

Use `trustServerCertificate=true` only for a local development server. Create the database/account first and inspect [`application.properties`](company/src/main/resources/application.properties) before startup, particularly its schema-generation behavior. Supply your own configuration; checked-in machine-specific settings are not shared credentials.

The examples below assume Spring Boot's default local port `8080`.

## Run the JSF application

This is a legacy Java EE WAR module with a Java 8 build configuration, including an endorsed-directory compiler setting. Use a compatible **JDK 8** build environment for this module; the backend and frontend do not share the same Java requirement.

1. Configure a Java EE 8 application server providing JSF, EJB, and JPA using the `javax.*` namespace. A Jakarta EE 9+ server is not a drop-in replacement.
2. Create the server-managed JTA datasource named `java:/OMARZOO`, or intentionally update [`persistence.xml`](schoolmangment/src/main/resources/META-INF/persistence.xml) to match your own datasource. Its persistence-unit name is `my_persistence_unit`.
3. Replace the machine-specific `upload.dir.files` and `upload.dir.img` paths in [`newproperties.properties`](schoolmangment/src/main/resources/newproperties.properties) with writable local directories.
4. In a terminal using JDK 8, build from the repository root:

```bash
cd schoolmangment
mvn clean package
```

5. Deploy `target/schoolmangment-1.0-SNAPSHOT.war` through your server's deployment tools. Open the deployed context and `UI/EmployeeAdminScreen.xhtml`; the host, port, and context depend on your server configuration.

Review any outbound mail settings before exercising email-related actions. Use sample employees and disposable attachments in a local database.

## API examples

Read-only examples, assuming the REST backend is running locally:

```bash
curl --fail http://localhost:8080/employee
curl --fail http://localhost:8080/employee/1
```

The second request returns `404` if employee `1` does not exist.

| Method | Route | Behavior |
| --- | --- | --- |
| GET | `/employee` | List employees |
| GET | `/employee/{id}` | Find one employee |
| POST | `/employee` | Create an employee from an `EmployeeDTO` |
| PUT | `/employee` | Update an employee |
| DELETE | `/employee/{id}` | Delete one employee |
| POST | `/employees` | Delete the supplied list of employee IDs |

`POST /employees` is a **bulk-delete operation**, not a creation endpoint. Inspect [`EmployeeDTO`](company/src/main/java/com/example/company/dto/EmployeeDTO.java) and the controller before crafting write requests.

## Code navigation

- [`company/.../controller/`](company/src/main/java/com/example/company/controller/): HTTP endpoints.
- [`company/.../services/`](company/src/main/java/com/example/company/services/): business operations.
- [`company/.../dto/`](company/src/main/java/com/example/company/dto/): request/response models.
- [`schoolmangment/.../UI/`](schoolmangment/src/main/webapp/UI/): administration screens.
- [`JSFManagedBean/`](schoolmangment/src/main/java/JSFManagedBean/): JSF page state and actions.
- [`SessionBeans/`](schoolmangment/src/main/java/SessionBeans/): EJB/JPA persistence operations.

## Verification and visual assets

This README was checked against the manifests, controller, managed bean, and persistence configuration. A database-backed run, application-server deployment, and exports were not tested during this documentation update.

The committed image/file directories include application content and uploads, rather than a verified screenshot gallery. Use sanitized demo records when adding future screenshots; do not publish employee documents or personal details.
