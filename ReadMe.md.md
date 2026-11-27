# SDLC Project Management Platform
## Technical Project Documentation

> **Project type:** Full-stack Software Development Lifecycle (SDLC) management platform  
> **Backend:** Java 21, Spring Boot, Spring Security, MongoDB  
> **Frontend:** React 19, Vite, JavaScript  
> **Primary capabilities:** Ticketing, RBAC, revision/version history, transactional workflows, project and organization management

---

## 1. Project Overview

The SDLC Project Management Platform is a web application for organizing software development work across organizations, projects, and features. It provides a centralized workspace in which team members can create and manage development tickets, testing tickets, and bug reports, while controlling access through organization-level and project-level roles.

The platform also maintains revision snapshots for development and test tickets. When ticket information changes, the application can record which fields changed, their previous and new values, who made the change, and when it happened. This gives teams a history of ticket evolution rather than only showing the latest state.

The backend exposes REST endpoints and uses Spring Security with JWT-based authentication. The React frontend provides the user interface for authentication, project navigation, ticket boards, ticket details, comments, revision history, dashboards, and worklogs.

### Main objectives

- Centralize project and software-development task tracking.
- Separate development, testing, and bug-tracking workflows.
- Restrict project and organization actions according to assigned roles.
- Preserve historical ticket revisions and field-level change information.
- Track ticket status transitions and testing execution.
- Support team collaboration through comments and mentions.
- Record project worklogs and provide reporting functionality.

---

## 2. Main Functional Modules

### 2.1 Organization and Project Management

The application supports organizations containing projects. Users can be added to organizations and projects, and project membership is associated with a project role.

The backend includes functionality for:
- Creating organizations and projects.
- Adding organization members.
- Adding project members.
- Retrieving organization projects and member details.
- Changing project member roles.
- Displaying organization and project summaries.

The project service generates project identifiers and associates the project with its organization. When a project is created, the creator is added as a project member with the `ADMIN` project role.

### 2.2 Ticketing System

The ticketing module organizes work around projects and features. The backend contains separate entities, controllers, services, repositories, and DTOs for development tickets, test tickets, and bug tickets.

#### Development tickets

Development tickets represent implementation work. The source includes support for:
- Creating development tickets under a feature.
- Retrieving ticket details and project/feature ticket lists.
- Updating ticket fields such as title, description, priority, and assignee.
- Updating ticket status.
- Viewing previous revisions.
- Tracking the current revision number.

#### Test tickets

Test tickets represent testing work associated with development work. The source includes:
- Creating test tickets.
- Editing test-ticket information.
- Updating test-case and execution statuses.
- Retrieving test-ticket details and revision history.
- Linking test tickets with development tickets and bug tickets.
- Creating manual bug reports and automated bug reports from test-ticket workflows.

#### Bug tickets

Bug tickets provide a separate record for defects. The backend includes bug ticket entities, services, repositories, controller endpoints, status and priority information, and ticket detail responses. The frontend includes bug-ticket cards, detail panels, and a bug-priority chart.

#### Ticket board in the frontend

The React frontend includes a ticket board organized into status columns. It displays development or test tickets, supports ticket detail views, and includes drag-and-drop-related handlers for moving tickets between statuses. Ticket creation and movement are passed through permission-related props such as `canCreateTicket` and `canMoveTickets`.

### 2.3 Comments and Mentions

The backend contains comment and mention controllers, services, repositories, and related frontend components.

The frontend includes:
- A ticket comment composer.
- A ticket comment list.
- A mention-aware editor.
- A mention renderer.

These features support collaboration and discussion in the context of tickets.

### 2.4 Worklog Management

The platform includes worklog functionality for project work tracking. The backend exposes endpoints to initialize, submit, retrieve recent, update, and check worklogs. It also contains worklog configuration, reporting, and report-entry entities and DTOs.

### 2.5 Dashboards and Statistics

Organization dashboard endpoints provide summary information and statistics for development tickets and bug tickets. The frontend includes summary cards and charts for ticket status and bug priority.

---

## 3. Role-Based Access Control (RBAC)

### 3.1 What RBAC means

Role-Based Access Control is a security model in which permissions are associated with roles rather than being assigned independently to every user. A user receives a role within a particular scope, and the application uses that role to determine which operations the user may perform.

For example, a project administrator may manage project membership, while a viewer may have read-oriented access.

### 3.2 Roles present in the source code

The backend defines the following organization roles:

| Organization role | Meaning at a conceptual level |
|---|---|
| `ADMIN` | Organization administration |
| `OWNER` | Organization ownership |
| `VIEWER` | Read-oriented participation |
| `WORKER` | Work-oriented participation |

The backend defines the following project roles:

| Project role | Meaning at a conceptual level |
|---|---|
| `ADMIN` | Project administration |
| `OWNER` | Project ownership |
| `DEV` | Development role |
| `TESTER` | Testing role |
| `VIEWER` | Read-oriented participation |
| `WORKER` | Work-oriented participation |

These are the role values declared in the enums. The exact allowed operations for each role should be understood from the relevant service and controller checks; the enum names alone do not prove a complete permission matrix.

### 3.3 How membership is represented

The backend has separate `OrganizationMember` and `ProjectMember` entities.

A project member is associated with:
- A project.
- An organization member.
- A user identifier.
- A project role.

The project service checks that an organization member belongs to the same organization as the project before adding that person to the project. It also prevents adding the same organization member to the same project more than once.

When a project is created, the creator is added to it with the `ADMIN` role.

### 3.4 Authentication and authorization

The backend uses Spring Security and a custom JWT filter.

The security configuration:
- Allows requests under `/public/**` without authentication.
- Requires authentication for configured user, organization, project, feature, and development-ticket routes.
- Restricts `/admin/**` using `hasRole("ADMIN")`.
- Uses stateless session management.
- Adds the JWT filter before Spring Security's username/password authentication filter.
- Uses BCrypt for password encoding.

The JWT filter looks for an `ACCESS_TOKEN` cookie. If a token is present, it extracts the username, validates the token, loads the user details, and places an authenticated principal in Spring Security's security context.

**Important distinction:** Spring Security's route-level authentication and `/admin/**` role check are visible in the security configuration. Organization and project membership checks also appear in service logic. Do not claim that every endpoint has a complete fine-grained permission matrix unless you have verified the individual controller and service checks.

### 3.5 Example RBAC request flow

1. A user signs in through the public authentication endpoint.
2. The backend authenticates the user and issues an access token according to the authentication implementation.
3. The frontend makes requests to protected endpoints.
4. The JWT filter reads the `ACCESS_TOKEN` cookie and validates it.
5. Spring Security establishes the authenticated user context.
6. The relevant service can resolve the user's organization membership and project membership.
7. The service applies its membership and role checks before performing the operation.

---

## 4. Ticket Version Control and Revision History

### 4.1 Purpose

Ticket version control preserves the history of changes made to a ticket. Instead of retaining only the latest title, description, priority, assignee, or status, the application can save snapshots as numbered revisions.

This is **application-level ticket versioning**. It is distinct from Git version control, which tracks changes to source-code files and branches.

### 4.2 Revision entities

The backend contains separate revision entities for development and test tickets:

- `DevTicketRevision`
- `TestTicketRevision`

The revision entities are stored in MongoDB collections:
- `dev_ticket_revisions`
- `test_ticket_revisions`

A development-ticket revision records fields including:
- Ticket key.
- Revision number.
- Ticket title and description.
- Project and feature references.
- Assignee and creator references.
- Status and priority.
- Target version identifier.
- User who made the change.
- Changed field names.
- Field-level change information.
- Creation timestamp.

Test-ticket revisions similarly preserve test-ticket information, including test-case status and execution status.

### 4.3 Revision creation workflow

The development-ticket service follows this general workflow when ticket fields are edited:

1. Retrieve the existing development ticket.
2. Resolve the acting user and their organization/project membership.
3. Compare incoming values with the current ticket values.
4. Record changed field names.
5. Store old and new values in a field-change structure.
6. If no fields changed, return without creating a new revision.
7. Update audit information such as the updater and update timestamp.
8. Increment the current revision number.
9. Save the updated ticket.
10. Create and save a revision snapshot containing the updated ticket state and change information.

The test-ticket service contains corresponding revision creation and retrieval functionality.

### 4.4 Avoiding unnecessary revisions

The development-ticket update implementation checks whether any fields actually changed. If the `changedFields` collection is empty, it returns without creating a revision.

This is useful because repeated submissions of identical values should not automatically create meaningless revision entries.

### 4.5 Revision history API and UI

The backend includes revision retrieval routes for development and test tickets:

- `GET /dev-ticket/{ticketKey}/revisions`
- `GET /test-ticket/{ticketKey}/revisions`

The exact base path is determined by the controller mappings and application routing configuration.

The frontend includes:
- `TicketRevisionPanel.jsx`
- `TicketRevisionCard.jsx`

The revision panel displays the number of revisions and sorts them in descending revision-number order. The revision card can display the revision number, changed fields, user information, and timestamp.

### 4.6 Example

Suppose a development ticket begins with:

| Field | Initial value |
|---|---|
| Title | Implement login API |
| Priority | MEDIUM |
| Assignee | Developer A |
| Revision | 1 |

A user changes the priority to `HIGH` and assigns the ticket to Developer B.

The application can record:

| Field | Previous value | New value |
|---|---|---|
| Priority | MEDIUM | HIGH |
| Assignee | Developer A | Developer B |

The ticket's current revision number is incremented, and a revision snapshot is saved. The revision history can then show who made the changes and when.

---

## 5. Transaction Management

### 5.1 What transaction management means

A database transaction groups related data operations into a logical unit of work. The objective is to prevent an operation from leaving related records in an inconsistent state if an error occurs.

The familiar ACID properties are:
- **Atomicity:** all operations in a transaction succeed or the transaction is rolled back.
- **Consistency:** the database moves from one valid state to another.
- **Isolation:** concurrent transactions are controlled according to the database's isolation behavior.
- **Durability:** committed changes persist.

### 5.2 Transaction annotations in the backend

The backend uses Spring's `@Transactional` annotation in service-layer methods.

Examples visible in the source include:
- Project creation and project-member addition in `ProjectService`.
- Development-ticket creation and update operations in `DevTicketService`.
- Test-ticket status and update operations in `TestTicketService`.
- Bug-ticket operations in `BugTicketService`.

Some methods explicitly use `@Transactional(rollbackFor = Exception.class)`, indicating that checked exceptions as well as runtime exceptions are intended to trigger rollback under Spring's transaction handling.

### 5.3 Example: project creation

The project service's project-creation method performs several related operations:

1. Generate a project identifier.
2. Retrieve the organization.
3. Initialize and update the organization's project identifier list.
4. Save the organization.
5. Associate the project with the organization.
6. Initialize and update the project's user list.
7. Save the project.
8. Add the creator as a project member with the `ADMIN` role.

These operations represent one logical business workflow. The method is annotated with `@Transactional`.

### 5.4 Example: ticket update and revision creation

A ticket edit can involve:
1. Updating the ticket's fields.
2. Updating its audit information.
3. Incrementing the current revision.
4. Saving the updated ticket.
5. Saving the corresponding revision snapshot.

These operations should remain consistent: a ticket update should not be treated as fully recorded if its associated revision snapshot fails to persist.

### 5.5 Database-specific qualification

The project uses Spring Data MongoDB, not a relational database. Spring's `@Transactional` annotation does not by itself prove that multi-document MongoDB transactions are active in every deployment. MongoDB transaction support depends on the configured transaction manager and MongoDB deployment topology (for example, replica-set or sharded-cluster support).

Therefore, describe the implementation accurately in an interview:

> "I used Spring's `@Transactional` at the service layer to define transaction boundaries around related business operations. Since the application uses MongoDB, actual multi-document rollback behavior depends on the MongoDB transaction manager and deployment configuration."

Do not claim that ACID behavior was empirically verified unless you have tested rollback behavior in the actual configured environment.

---

## 6. Backend Architecture

The backend follows a layered Spring Boot structure.

```text
Client / React Frontend
          |
          v
     REST Controllers
          |
          v
      Service Layer
          |
          v
     Repository Layer
          |
          v
       MongoDB
```

### Main backend packages

| Package | Responsibility |
|---|---|
| `config` | Spring Security configuration and JWT filter |
| `controller` | REST API endpoints |
| `dto` | Request and response data transfer objects |
| `entity` | MongoDB document/domain models |
| `enums` | Roles, statuses, priorities, and other fixed values |
| `exception` | Global exception handling |
| `repository` | MongoDB data access interfaces |
| `service` | Business logic and transaction boundaries |
| `utils` | JWT utility functions |

### Main controllers

- `PublicController`
- `UserController`
- `OrganizationController`
- `ProjectController`
- `FeatureController`
- `DevTicketController`
- `TestTicketController`
- `BugController`
- `CommentController`
- `MentionController`
- `WorklogController`
- `OrganizationDashboardController`
- `AdminController`

### Main services

- `UserService`
- `OrganizationService`
- `ProjectService`
- `DevTicketService`
- `TestTicketService`
- `BugTicketService`
- `CommentService`
- `FeatureService`
- `WorklogService`
- `OrganizationDashBoardService`

### Why use a layered architecture?

- Controllers handle HTTP requests and responses.
- Services contain business rules and coordinate operations.
- Repositories isolate persistence and database queries.
- Entities represent stored domain data.
- DTOs define API request and response shapes.

This separation makes the application easier to maintain, test, and extend.

---

## 7. Frontend Architecture

The frontend is built using React 19 and Vite.

### Main frontend structure

```text
src/
├── app/
│   └── Router.jsx
├── components/
│   ├── editor/
│   ├── organizations/
│   ├── projects/
│   └── shared/
├── hooks/
├── layouts/
├── lib/
├── pages/
├── services/
├── stores/
├── App.jsx
└── main.jsx
```

### Main frontend technologies

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| Vite | Development server and build tooling |
| React Router | Client-side navigation and protected routes |
| Axios | HTTP communication with backend APIs |
| Zustand | Authentication/global client state |
| TanStack React Query | Server-state and data-fetching support (dependency present) |
| Recharts | Charts and dashboard visualizations |
| React Hook Form | Form handling (dependency present) |
| Zod | Schema validation (dependency present) |
| Tailwind CSS | Utility-first styling |
| Lucide React | Icons |
| Sonner | Toast notifications |

The frontend router protects application routes based on authentication state. Unauthenticated users are redirected to the login page. The application includes pages for login, signup, projects, and project features.

---

## 8. Technology Stack

### Backend

- Java 21
- Spring Boot 4.1.1
- Spring Web MVC / REST
- Spring Security
- Spring Data MongoDB
- JWT (`jjwt` 0.12.6)
- BCrypt password encoder
- Maven
- Lombok
- Spring Data Redis dependency
- Spring Mail dependency

### Database and persistence

- MongoDB through Spring Data MongoDB.
- MongoDB document entities and repository interfaces.
- Separate collections for ticket revision records and revision-history records.

### Frontend

- React 19
- Vite
- JavaScript
- React Router
- Axios
- Zustand
- Tailwind CSS
- Recharts
- Lucide React

**Dependency note:** Redis and Mail dependencies are present in the backend Maven configuration. Their presence alone does not establish the exact production use or deployment configuration of those services.

---

## 9. Important Data Models

The backend defines entities including:

| Entity | Purpose |
|---|---|
| `User` | User account information |
| `Organization` | Organization data |
| `OrganizationMember` | User membership within an organization |
| `Project` | Project data |
| `ProjectMember` | User membership and role within a project |
| `Feature` | Feature/work grouping |
| `DevTicket` | Development task |
| `TestTicket` | Testing task |
| `BugTicket` | Defect record |
| `DevTicketRevision` | Development-ticket snapshot |
| `TestTicketRevision` | Test-ticket snapshot |
| `DevTicketStatusHistory` | Development-ticket status history |
| `TestTicketStatusHistory` | Test-ticket status history |
| `TicketComments` | Ticket discussion/comments |
| `Worklog` | Worklog data |
| `ProjectWorklogConfig` | Project worklog configuration |

---

## 10. End-to-End Example Workflow

Consider a team developing a software feature.

1. A user registers and logs in.
2. The user creates an organization.
3. The organization creates a project.
4. The creator becomes a project member with the `ADMIN` role.
5. Other organization members are added to the project with suitable project roles.
6. A feature is created within the project.
7. A development ticket is created under the feature.
8. A tester creates or works with a test ticket associated with the development work.
9. If testing identifies a defect, a bug ticket can be created.
10. Team members update ticket details and statuses.
11. The backend records ticket revisions and status history through the relevant service logic.
12. Team members inspect ticket comments and previous revisions in the frontend.
13. Worklogs can be initialized, submitted, retrieved, and updated.
14. Organization dashboards display ticket summaries and statistics.

---

## 11. Important Design Decisions

### Separate ticket types

Development tickets, test tickets, and bug tickets have different workflows and data requirements. Keeping separate domain models and services makes those differences explicit.

### Role-based membership at two scopes

Organization membership and project membership are represented separately. This allows the system to distinguish a user's organization relationship from their role on an individual project.

### Revision snapshots

Revision records preserve ticket state over time. Field-level change data makes it easier to understand what changed rather than simply seeing a sequence of full records.

### Service-layer business logic

Business operations are placed in services rather than being implemented entirely inside REST controllers. This supports reuse and gives transaction boundaries a natural location.

### Frontend component separation

Ticket boards, ticket cards, detail dialogs, revision panels, comments, and organization/project components are separated into reusable React components.

---

## 12. Interview Preparation: Questions and Answers

### Q1. What is the purpose of this project?

It is a full-stack SDLC management platform that helps teams organize organizations, projects, features, development tickets, test tickets, bugs, comments, and worklogs. It also provides role-based access and ticket revision history.

### Q2. What is RBAC?

RBAC stands for Role-Based Access Control. Instead of assigning every permission individually to every user, the system associates users with roles and uses those roles to control access to operations.

### Q3. Why are organization roles and project roles separate?

A user's responsibility at the organization level can differ from their responsibility within a particular project. Separate membership models allow the application to represent those scopes independently.

### Q4. How does JWT authentication work here?

The backend uses a JWT filter that looks for an `ACCESS_TOKEN` cookie. It validates the token, extracts the username, loads user details, and sets the authenticated principal in Spring Security's context.

### Q5. What is ticket version control?

It is the tracking of successive versions of a ticket. When supported ticket fields change, the application increments the revision number and saves a snapshot with change details.

### Q6. Is this Git version control?

Not in the ticket revision implementation described here. Git tracks source-code changes; this project tracks changes to ticket records such as title, description, priority, assignee, and status.

### Q7. How do you avoid creating unnecessary revisions?

The development-ticket update logic compares incoming values with existing values. If no fields changed, it returns without creating a new revision.

### Q8. What is transaction management?

Transaction management defines boundaries around related database operations so that a logical business operation can be handled consistently and, when supported by the configured database transaction infrastructure, rolled back on failure.

### Q9. Why use `@Transactional`?

It marks a service method as a transaction boundary. It is useful when a workflow updates multiple related records, such as saving a project and its membership information or saving a ticket and its revision snapshot.

### Q10. Why use MongoDB?

The implementation uses Spring Data MongoDB and document-oriented entities. The project stores domain objects and revision snapshots as MongoDB documents.

### Q11. What is the role of a repository?

A repository abstracts database access. The service layer calls repository methods to save, retrieve, and query entities without embedding database access code directly in controllers.

### Q12. What is the difference between a controller and a service?

A controller handles incoming HTTP requests and returns responses. A service implements business logic, validates domain relationships, coordinates repositories, and may define transaction boundaries.

### Q13. Why separate development and test tickets?

They represent different stages and responsibilities in the SDLC. Development tickets track implementation work, while test tickets track test-case and execution information.

### Q14. How is the frontend protected?

The React router checks authentication state and redirects unauthenticated users to the login page. The backend separately protects API routes using Spring Security and JWT authentication.

### Q15. What happens when a ticket is edited?

The service retrieves the ticket, compares its existing values with the requested values, records changed fields, updates the ticket and revision number, and creates a revision snapshot.

---

## 13. Resume-Ready Project Entry

**SDLC Project Management Platform | Java, Spring Boot, React, MongoDB**

- Developed a full-stack SDLC platform with organization/project management, development and testing ticket workflows, bug tracking, and team collaboration.
- Implemented role-based access control using organization-level and project-level membership roles, with JWT authentication and Spring Security.
- Built ticket revision tracking with numbered snapshots, field-level change records, and audit information to preserve ticket history.
- Used Spring service-layer transaction boundaries for related project and ticket operations.
- Developed a React frontend with protected routes, ticket boards, revision panels, comments, dashboards, and worklog interfaces.

---

## 14. Accuracy Notes and What to Verify Before an Interview

This documentation is based on the uploaded backend and frontend source archives. A few implementation details should be verified in the running environment before making stronger claims:

1. **MongoDB transaction behavior:** Confirm that a MongoDB transaction manager is configured and that the MongoDB deployment supports transactions. The `@Transactional` annotations alone do not prove successful multi-document rollback.
2. **Fine-grained RBAC:** Review the full controller and service checks before claiming a specific permission matrix for every role.
3. **JWT cookie settings:** Verify token expiry, signing-key configuration, cookie `HttpOnly`, `Secure`, and `SameSite` settings in the actual deployment.
4. **Version-control scope:** Describe the implemented feature as ticket revision/version history, not Git integration.
5. **Testing and deployment:** Do not claim automated test coverage, CI/CD, cloud deployment, or production scale unless supported by separate implementation evidence.

---

## 15. Short Project Summary

The SDLC Project Management Platform is a full-stack application for managing software projects and their development lifecycle. Its key engineering features are organization- and project-scoped RBAC, JWT-based authentication, separate development/testing/bug ticket workflows, ticket revision snapshots with field-level change tracking, and service-layer transaction boundaries. The backend is implemented with Java, Spring Boot, Spring Security, and MongoDB, while the frontend uses React and Vite.
