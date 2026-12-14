# University ERP

University ERP (Enterprise Resource Planning) is a web application for managing four kinds of university records in one place: students, teachers, departments, and courses. The project demonstrates how a server-rendered application can give teachers responsibility for maintaining records while giving students directory access and a way to update their own display name.

## Features and access

| Record | List page | Fields shown alongside the record ID |
| --- | --- | --- |
| Students | `/students` | Name, roll number, email |
| Teachers | `/teachers` | Name, employee ID, email |
| Departments | `/departments` | Name |
| Courses | `/courses` | Name, course code, credits |

| Action | Teacher | Student |
| --- | --- | --- |
| View all four directories | Yes | Yes |
| Use directory add, edit, and delete controls | Yes | No |
| View and edit own student profile | No | Yes, with edits limited to the display name |

The home and sign-in pages are public. Directory pages require sign-in. Teachers use the same forms for adding and editing records, and the list pages prompt for confirmation before deletion. On the student profile page, the application uses the signed-in email address to decide which record to update.

## Architecture

The application uses Java 17 and Spring Boot 3.4.2. Spring MVC routes browser requests, Spring Security 6 handles session-based sign-in and role checks, and Thymeleaf renders the HTML. Spring Data JPA and Hibernate map Java entities to PostgreSQL tables. Lombok generates entity accessors, Maven builds the project, and Spring Boot Actuator supplies the configured health endpoint.

```mermaid
flowchart LR
    Browser -->|HTTP request| Security["Spring Security"]
    Security -->|Authorized page request| Controller["Spring MVC controllers"]
    Controller --> Service["Transactional services"]
    Service --> Repository["Spring Data JPA repositories"]
    Repository --> DB[(PostgreSQL)]
    Security -->|Email lookup at sign-in| Identity["CustomUserDetailsService"]
    Identity --> Repository
    Controller -->|Model and view name| Template["Thymeleaf templates"]
    Template -->|Rendered HTML| Browser
```

On form submission, the controller passes the bound record to a transactional service. An edit loads the existing record by ID and applies the editable fields. Directory forms redirect to their list page after saving. The four tables have generated numeric IDs. The schema enforces uniqueness for student roll numbers, teacher employee IDs, email addresses within each people table, department names, and course codes. Hibernate updates the schema at startup, then the application seeds a demo account for each role if its email address is absent.

## Run locally

Use the demo with sample data on a private development machine.

### With Docker Compose

1. Start Docker with the Compose plugin available and open a terminal in the repository root.
2. Build and start the application and database.

   ```sh
   docker compose up --build -d
   docker compose ps
   ```

3. Open the [local sign-in page](http://localhost:8080/login). If startup fails, run `docker compose logs app postgres`.
4. Stop the stack with `docker compose down`. The `postgres_data` volume keeps the database between runs.

Compose publishes the app on host port `8080` and PostgreSQL on host port `5433`. Inside the Compose network, the app connects to `postgres:5432` and starts after the PostgreSQL health check passes. [Compose configuration](compose.yaml) · [Docker build](Dockerfile)

### With Java and PostgreSQL

1. Install JDK 17 and Maven, and start a local PostgreSQL server. Open `psql -U postgres -d postgres` as the local database administrator. Create the application role and database, and enter a local password when prompted.

   ```sql
   CREATE ROLE erp_user LOGIN;
   \password erp_user
   CREATE DATABASE university_db OWNER erp_user;
   ```

2. From the repository root, configure the database connection and run the application. These commands assume PostgreSQL is on port `5432`. Adjust the URL for a different host or port. Disabling Spring Boot's Compose integration keeps the app pointed at the database you started.

   **Windows PowerShell**

   ```powershell
   $dbCredential = Get-Credential -UserName erp_user -Message 'Enter the PostgreSQL password'
   $env:SPRING_DATASOURCE_URL = 'jdbc:postgresql://localhost:5432/university_db'
   $env:SPRING_DATASOURCE_USERNAME = $dbCredential.UserName
   $env:SPRING_DATASOURCE_PASSWORD = $dbCredential.GetNetworkCredential().Password
   $env:SPRING_DOCKER_COMPOSE_ENABLED = 'false'
   mvn spring-boot:run
   ```

   **Bash**

   ```bash
   read -rsp 'PostgreSQL password: ' SPRING_DATASOURCE_PASSWORD
   printf '\n'
   export SPRING_DATASOURCE_PASSWORD
   export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/university_db'
   export SPRING_DATASOURCE_USERNAME=erp_user
   export SPRING_DOCKER_COMPOSE_ENABLED=false
   mvn spring-boot:run
   ```

   In Bash, `bash ./mvnw spring-boot:run` uses the repository's wrapper to download and run Maven 3.9.12. [Wrapper configuration](.mvn/wrapper/maven-wrapper.properties) · [Application configuration](src/main/resources/application.properties)

3. Open the [local sign-in page](http://localhost:8080/login). Press `Ctrl+C` in the terminal to stop the app.

### Try both roles

1. Enter `teacher@university.edu` in the **Username** field and use the demo password shown next to the teacher label on the sign-in page. Open **Courses**, add a sample course with a unique code, and check that it appears in the list.
2. Sign out, then enter `student@university.edu` and use the demo password shown for the student role. Open **Courses** to see the same record with read-only access.
3. Select **My Profile** from a directory page, update the display name, and save.

## Tests

| Layer | Test cases | What they exercise |
| --- | ---: | --- |
| Service | 30 | CRUD delegation, field updates, and lookup failures with JUnit 5 and Mockito |
| Repository | 30 | JPA persistence and queries with an embedded H2 database |
| MVC and authorization | 55 | Views, redirects, and role checks with MockMvc, mock users, and mocked services |
| Application startup | 1 | Loading the Spring Boot context with the configured datasource |

Run the service, repository, and MVC suites without PostgreSQL.

```sh
mvn '-Dtest=*RepositoryTest,*ServiceTest,*IntegrationTest' test
```

All 115 tests in those three suites passed in a local run with Maven 3.9.12 on JDK 21. With a temporary H2 datasource, the startup test also passed. A local browser-facing smoke test against that datasource verified both demo sign-ins, teacher course creation, student directory access, and student profile editing.

To include the startup test against PostgreSQL, run `mvn test` from the terminal configured in the Java and PostgreSQL setup. Use a disposable database because startup updates the schema and inserts demo records.

GitHub Actions runs the repository, service, and MVC suites on JDK 17 and uploads Maven Surefire reports from `target/surefire-reports/`. [CI workflow](.github/workflows/ci.yml) · [Test sources](src/test/java/com/university/erp)

## Repository guide

| Path | Contents |
| --- | --- |
| [`src/main/java/com/university/erp`](src/main/java/com/university/erp) | Application entry point, MVC controllers, services, JPA entities and repositories, security configuration, and seed data |
| [`src/main/resources/templates`](src/main/resources/templates) | Thymeleaf home and sign-in pages, list and form pages for each directory, and the student profile |
| [`src/main/resources/application.properties`](src/main/resources/application.properties) | Application port, PostgreSQL connection, Hibernate settings, and Actuator settings |
| [`src/test`](src/test) | Unit tests, Spring test slices, the startup test, and test configuration |
| [`pom.xml`](pom.xml) | Maven dependencies, Java target, and Spring Boot packaging |
| [`Dockerfile`](Dockerfile) and [`compose.yaml`](compose.yaml) | Container build, database startup, port mappings, and persistence |

## Scope and limitations

- The four record types are independent. Enrollment, teacher-course assignments, and department membership are outside the current data model.
- Startup accounts use fixed demo credentials. The student and teacher creation forms save submitted passwords without hashing, while database sign-in expects BCrypt hashes. Account provisioning needs work before real use.
- Record deletion currently uses GET requests. The student controller records a future switch to DELETE.

## Author

**Mohammad Moin Uddin Moin** is the sole commit author in the available Git history. His changes include the initial application, login and container setup updates, repository and service work for all four record types, and automated tests.
