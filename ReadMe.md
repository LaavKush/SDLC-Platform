<div align="center">

# SDLC Project Management Platform

**An enterprise-grade Software Development Lifecycle (SDLC) workspace featuring dual-scope RBAC, isolated Dev/QA/Bug pipelines, field-level ticket revision snapshots, and service-layer transaction boundaries.**

<p>
  <img src="https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/MongoDB-NoSQL-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-Styling-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</p>

[Overview](#overview) • [Core Capabilities](#core-capabilities) • [Architecture](#system-architecture) • [Security & RBAC](#security--role-based-access-control) • [Revision Control](#ticket-version-control) • [Tech Stack](#technology-stack) • [Getting Started](#getting-started) • [Data Models](#data-models-overview)

</div>

---

## Overview

The **SDLC Project Management Platform** is an engineering workspace designed to coordinate software delivery across organizations, projects, and product features. Unlike generic task trackers, it separates implementation, quality assurance, and defect resolution into dedicated domain pipelines while preserving a complete, immutable audit trail of ticket changes over time.

Built on **Java 21**, **Spring Boot**, and **MongoDB** on the backend, paired with a **React 19** and **Vite** frontend, the platform enforces stateless JWT cookie authentication, multi-tiered Role-Based Access Control (RBAC), and structured service-layer transaction boundaries.

---

## Core Capabilities

| Capability | Architectural Highlights |
| :--- | :--- |
| **Multi-Tenant Hierarchy** | **Workspace Isolation:** Manage multiple organizations containing distinct projects and feature groupings.<br>**Membership Governance:** Add users to organizations and assign granular project-level roles (`ADMIN`, `OWNER`, `DEV`, `TESTER`, `WORKER`, `VIEWER`).<br>**Automated Ownership:** Project creators are automatically provisioned with the `ADMIN` project role within a single transactional workflow. |
| **Specialized SDLC Pipelines** | **Development Tickets (`DevTicket`):** Track core feature implementation, priority, assignees, and lifecycle states.<br>**Test Tickets (`TestTicket`):** Manage QA test cases, execution statuses, and direct linkages to development tasks.<br>**Bug Tickets (`BugTicket`):** Track defects generated manually or directly from failed test-ticket workflows, complete with severity metrics.<br>**Interactive Kanban Board:** Drag-and-drop status transitions governed by UI and API permission checks (`canCreateTicket`, `canMoveTickets`). |
| **Ticket Revision Control** | **Immutable Snapshots:** Every valid edit to a development or test ticket increments its revision counter and persists a snapshot in `dev_ticket_revisions` or `test_ticket_revisions`.<br>**Field-Level Diffing:** Tracks exact modified fields, storing previous values, new values, modifier identity, and timestamps.<br>**No-Op Guard:** Prevents database bloat by comparing incoming payloads against existing state and skipping revision creation if no fields changed. |
| **Collaboration & Analytics** | **Contextual Discussions:** Rich ticket comment threads featuring `@mention` parsing and rendering.<br>**Worklog Tracking:** Initialize, submit, update, and audit engineering worklogs against configurable project rules.<br>**Executive Dashboards:** Real-time organization metrics and charts (powered by Recharts) visualizing ticket distributions and bug priority breakdowns. |

---

## System Architecture

<div align="center">
  <img src="./SDLC%20Platform%20System%20Architecture.png" alt="SDLC Platform System Architecture" width="100%" />
  <p><em>End-to-end decoupled client-server architecture with stateless security and layered domain services.</em></p>
</div>

<br />

The platform is engineered around a decoupled client-server model with a layered Spring Boot backend:

- **Client Layer (Frontend):** Built with React 19, Vite, Axios, and Zustand, providing interfaces for dashboards, Kanban ticket management, project/team administration, reports, and settings.
- **Server Layer (Backend):** Built with Java 21 and Spring Boot, communicating via JSON over REST APIs. Enforces stateless JWT authentication via Spring Security, dual-scope RBAC, and `@Transactional` service boundaries across core domain services (`Ticket`, `Project`, `User & Role`, `Version & Revision`, `Worklog`, and `Notification` services).
- **Data Layer:** Powered by MongoDB, storing documents across dedicated collections for `Users`, `Projects`, `Tickets`, `Revisions`, `Worklogs`, and `Organizations`.

### Repository Structure

```text
├── SDLC Platform System Architecture.png
├── backend/
│   └── src/main/java/com/sdlc/platform/
│       ├── config/         # Spring Security & JWT authentication filters
│       ├── controller/     # REST endpoints (DevTicket, TestTicket, Bug, Worklog, etc.)
│       ├── dto/            # Request/Response data transfer objects
│       ├── entity/         # MongoDB document models & revision entities
│       ├── enums/          # Domain roles, ticket statuses, and priorities
│       ├── exception/      # Centralized exception handling
│       ├── repository/     # Spring Data MongoDB interfaces
│       ├── service/        # Core business logic & @Transactional boundaries
│       └── utils/          # JWT token generation & validation utilities
│
└── frontend/
    └── src/
        ├── app/            # Protected & public route definitions
        ├── components/     # Reusable boards, revision panels, editors & charts
        ├── hooks/          # Custom React hooks
        ├── layouts/        # Application shell & navigation layouts
        ├── pages/          # Feature views, dashboards, login & signup
        ├── services/       # Axios API client modules
        └── stores/         # Zustand global authentication & UI state
```

---

## Security & Role-Based Access Control

### Stateless Cookie Authentication

1. **Credential Verification:** Users authenticate via `/public/**` endpoints using BCrypt-hashed credentials.
2. **Token Issuance:** The server issues a signed JWT stored securely in an `ACCESS_TOKEN` cookie.
3. **Request Interception:** A custom Spring Security filter intercepts incoming requests, extracts and validates the token, and populates the `SecurityContext` without maintaining server-side session state.

### Dual-Scope Permission Model

Permissions are evaluated hierarchically across two distinct scopes:

| Scope | Available Roles | Governance Responsibility |
| :--- | :--- | :--- |
| **Organization** | `OWNER` `ADMIN` `WORKER` `VIEWER` | Manages organization settings, global member rosters, and project creation. |
| **Project** | `OWNER` `ADMIN` `DEV` `TESTER` `WORKER` `VIEWER` | Controls ticket creation, board state transitions, QA verification, and member roles within a specific project. |

---

## Ticket Version Control

To maintain auditability across fast-moving sprints, ticket updates execute an atomic compare-and-snapshot pipeline:

```text
Incoming Edit Request
        │
        ▼
[Compare Fields with Current DB State]
        │
        ├── No Changes Detected ──► Return Early (No Revision Created)
        │
        └── Changes Detected
                │
                ├──► 1. Record changed field names + { oldValue, newValue }
                ├──► 2. Increment ticket currentRevision counter
                ├──► 3. Persist updated ticket document
                └──► 4. Insert immutable snapshot into *_ticket_revisions
```

- **Revision Endpoints:** `GET /dev-ticket/{ticketKey}/revisions` and `GET /test-ticket/{ticketKey}/revisions`
- **Frontend UI:** `TicketRevisionPanel.jsx` renders reverse-chronological revision cards detailing who modified each field and when.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Core** | Java 21, Spring Boot 4.1.1, Spring Web MVC, Lombok |
| **Security** | Spring Security, `jjwt` (0.12.6), BCrypt |
| **Database** | MongoDB, Spring Data MongoDB (`@Transactional` service boundaries) |
| **Frontend Core** | React 19, Vite, JavaScript (ES2024+), React Router |
| **State & Data** | Zustand, TanStack React Query, Axios, React Hook Form, Zod |
| **UI & Charts** | Tailwind CSS, Recharts, Lucide React, Sonner |

---

## Getting Started

### Prerequisites

- **Java Development Kit (JDK):** Version 21 or higher
- **Node.js:** Version 20+ and `npm`
- **MongoDB:** Running local instance or MongoDB Atlas cluster *(Replica Set recommended for multi-document transaction support)*

### 1. Backend Setup

```bash
# Navigate to the backend directory
cd backend

# Configure environment variables (or update src/main/resources/application.properties)
export MONGODB_URI="mongodb://localhost:27017/sdlc_platform"
export JWT_SECRET="your-256-bit-secret-key"

# Build and run the Spring Boot application
./mvnw spring-boot:run
```

### 2. Frontend Setup

```bash
# Navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Configure backend API URL in .env
echo "VITE_API_BASE_URL=http://localhost:8080" > .env

# Start the Vite development server
npm run dev
```

---

## Data Models Overview

| Entity | Collection / Domain Responsibility |
| :--- | :--- |
| `User` | Core platform user credentials and profile data |
| `Organization` / `OrganizationMember` | Top-level tenant container and user-organization mapping |
| `Project` / `ProjectMember` | Project workspace and scoped user role assignments |
| `Feature` | Logical grouping for development and testing tasks |
| `DevTicket` / `TestTicket` / `BugTicket` | Specialized domain entities for implementation, QA, and defects |
| `DevTicketRevision` / `TestTicketRevision` | Historical snapshots with field-level diffs |
| `DevTicketStatusHistory` / `TestTicketStatusHistory` | Audit logs of workflow state transitions |
| `TicketComments` | Threaded discussions with user mention metadata |
| `Worklog` / `ProjectWorklogConfig` | Time tracking entries and project-level logging policies |
