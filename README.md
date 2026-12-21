# FIXNOW

FIXNOW is a home-service request application. Customers submit jobs, technicians accept and complete them, and administrators monitor requests and can assign eligible technicians.

## Capabilities

- Registration and session login for customer and technician accounts. The demo data includes an administrator role.
- Customer requests with a timeline, skill-based technician matching, and manual assignment for administrators.
- Technician availability, job acceptance and completion, request chat for participants, and one review per completed request.

## Stack

| Layer | Technology |
| --- | --- |
| Web UI | Thymeleaf, CSS, and JavaScript |
| Application | Java 17, Spring Boot 3.5.5, Spring MVC, Spring Security |
| Data | Spring Data JPA, Hibernate, in-memory H2 in the checked configuration |
| Build and tests | Maven Wrapper, JUnit, Spring Boot Test, MockMvc |

## Run locally

Use a JDK 17 installation and the Maven Wrapper. The first run downloads Maven and project dependencies.

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Open [localhost:8080](http://localhost:8080/). H2 data resets when the app stops. Run this demo locally with disposable data. The repository seeds demo accounts and enables the H2 console. Release hardening, including replacing demo accounts and securing state-changing requests, is outside this demo.

## Engineering notes

- [Architecture, database, and routes](docs/architecture.md)
- Run `./mvnw test` or `mvnw.cmd test` for the integration suite. It exercises registration, role filtering, request assignment, review eligibility, and chat access against H2.
- Verification on source commit `bfe3c01` ran 15 tests with zero failures, errors or skips using the Maven Wrapper. The tests use H2 and MockMvc. No hosted deployment was tested.

FIXNOW is a collaborative academic project. Contributor attribution is recorded in [Git history](https://github.com/youssef-011/FIXNOW-Advanced-Programming-Project/graphs/contributors), including contributions from [@Feras81qwd](https://github.com/Feras81qwd).
