# Architecture and data model

The server renders Thymeleaf pages. Session authentication and role rules protect the controllers. Controllers pass workflow decisions to services, which use Spring Data repositories to read and write H2.

```mermaid
flowchart LR
  Browser --> Security["Session filter and role rules"]
  Security --> MVC["Spring MVC controllers"]
  MVC --> Views["Thymeleaf pages"]
  MVC --> Services["Request, dispatch, review, and chat services"]
  Services --> JPA["Spring Data JPA repositories"]
  JPA --> H2[("H2 in memory")]
```

## Data model

The diagram shows application relationships from the JPA entities. The technician-to-user link is unique in the mapping and marked without a database foreign-key constraint.

```mermaid
erDiagram
  USERS o|--o| TECHNICIANS : "linked profile"
  USERS o|--o{ SERVICE_REQUESTS : "creates"
  TECHNICIANS o|--o{ SERVICE_REQUESTS : "assigned to"
  USERS o|--o{ REVIEWS : "writes"
  TECHNICIANS o|--o{ REVIEWS : "receives"
  SERVICE_REQUESTS o|--o{ REVIEWS : "reviewed by workflow"
  SERVICE_REQUESTS o|--o{ MESSAGES : "contains"
  USERS o|--o{ MESSAGES : "sends"
  USERS o|--o{ MESSAGES : "receives"
```

The service layer limits reviews to one per eligible completed request. Request status values are `PENDING`, `ASSIGNED`, `ACCEPTED`, and `COMPLETED`. A technician can be unassigned when a request is created.

## Mapped routes

| Area | Methods and paths |
| --- | --- |
| Account | `GET /login`, `GET /register`, `POST /login`, `POST /register`, `POST /logout` |
| Customer requests | `GET /customer/dashboard`, `GET /customer/request/new`, `POST /customer/request/new`, `GET /customer/request/{id}` |
| Customer reviews | `GET /customer/review/new`, `POST /customer/review/new` |
| Technician | `GET /technician/dashboard`, `POST /technician/availability`, `POST /technician/request/{id}/accept`, `POST /technician/request/{id}/complete` |
| Administrator | `GET /admin/dashboard`, `POST /admin/request/{requestId}/assign/{technicianId}` |
| Request chat | `GET /api/chat/{requestId}`, `POST /api/chat/send` |

The account and dashboard routes use HTML forms and views. The chat controller returns JSON and restricts access to request participants.
