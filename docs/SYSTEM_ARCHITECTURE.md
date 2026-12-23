
# HEIMS — System Architecture

## 1. Introduction

This document describes the technical architecture of HEIMS (Hospital Equipment Intelligence & Management System).

It defines the major software components, their responsibilities, communication patterns, data flow, security boundaries, and deployment structure.

This document is the architectural reference for all implementation work.

## 2. Architecture Overview

HEIMS will use a modular monolithic architecture with independently organised frontend and backend applications.

The system consists of:

1. Frontend application.
2. Backend REST API.
3. Relational database.
4. Analytics engine.
5. AI-assisted analysis layer.
6. Experimental machine-learning component.
7. Authentication and authorisation system.
8. External deployment infrastructure.

The frontend and backend will be separate applications, while the backend will initially remain a single deployable application organised into well-defined modules.

Microservices are explicitly excluded from the initial architecture.

## 3. Technology Stack

### 3.1 Frontend

| Technology | Responsibility |
|---|---|
| React | User interface |
| TypeScript | Type safety |
| Vite | Development and build tooling |
| Tailwind CSS | Styling |
| shadcn/ui | Reusable interface components |
| Recharts | Data visualisation |
| React Router | Application navigation |
| TanStack Query | Server-state fetching and caching |
| React Hook Form | Form management |
| Zod | Frontend validation |

### 3.2 Backend

| Technology | Responsibility |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API framework |
| Pydantic | Request and response validation |
| SQLAlchemy | Database ORM |
| Alembic | Database migrations |
| PostgreSQL | Persistent relational storage |
| Pandas | Data analysis |
| NumPy | Numerical processing |
| Scikit-learn | Machine learning |

### 3.3 Testing

| Technology | Responsibility |
|---|---|
| Pytest | Backend tests |
| Vitest | Frontend unit tests |
| React Testing Library | Component tests |
| Playwright | End-to-end browser tests |

### 3.4 Infrastructure

| Technology | Responsibility |
|---|---|
| Git | Version control |
| GitHub | Source code and collaboration |
| Docker | Application containerisation |
| Docker Compose | Local multi-container environment |
| Cloud platform | Online demonstration |

Technology versions MUST be selected and pinned during project setup rather than assumed in documentation.

## 4. High-Level Architecture

```text
                    HEIMS USERS
                         |
                         v
               REACT FRONTEND
                React + TypeScript
                         |
                    HTTPS / REST
                         |
                         v
                 FASTAPI BACKEND
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     AUTH & RBAC    BUSINESS LOGIC   API VALIDATION
          |              |
          |       +------+-----------------------+
          |       |      |          |            |
          v       v      v          v            v
        USERS  EQUIPMENT MAINT.  WORK ORDERS  REPORTS
                         |
                         v
                 ANALYTICS ENGINE
                         |
                +--------+---------+
                |                  |
                v                  v
          RELIABILITY         MAINTENANCE
           ANALYTICS           ANALYSIS
                |                  |
                +--------+---------+
                         |
                         v
                    AI LAYER
                         |
             +-----------+-----------+
             |                       |
             v                       v
        AI ASSISTANT           ML COMPONENT
             |                       |
             +-----------+-----------+
                         |
                         v
                  POSTGRESQL
```

The diagram represents logical responsibilities. Actual data access MUST be controlled by backend services and repositories. The AI layer MUST NOT bypass normal authorisation or access controls.

## 5. Frontend Architecture

### 5.1 Responsibilities

The frontend is responsible for:

- Displaying application pages.
- Providing navigation.
- Collecting user input.
- Performing basic client-side validation.
- Calling backend APIs.
- Displaying API responses.
- Displaying dashboards and charts.
- Managing loading, success, empty, and error states.
- Providing a responsive user experience.

Business rules and permission enforcement MUST remain on the backend.

### 5.2 Frontend Directory Structure

```text
frontend/
|
├── public/
|
├── src/
|   |
|   ├── assets/
|   |
|   ├── components/
|   |   ├── ui/
|   |   ├── tables/
|   |   ├── forms/
|   |   ├── charts/
|   |   └── common/
|   |
|   ├── layouts/
|   |   ├── MainLayout.tsx
|   |   └── AuthLayout.tsx
|   |
|   ├── pages/
|   |   ├── LoginPage.tsx
|   |   ├── DashboardPage.tsx
|   |   ├── NotFoundPage.tsx
|   |   └── SettingsPage.tsx
|   |
|   ├── features/
|   |   ├── equipment/
|   |   ├── maintenance/
|   |   ├── work-orders/
|   |   ├── breakdowns/
|   |   ├── analytics/
|   |   ├── inspections/
|   |   ├── spare-parts/
|   |   ├── lifecycle/
|   |   ├── reports/
|   |   ├── notifications/
|   |   └── ai-insights/
|   |
|   ├── hooks/
|   ├── services/
|   ├── types/
|   ├── utils/
|   ├── routes/
|   ├── App.tsx
|   └── main.tsx
|
├── package.json
├── vite.config.ts
└── Dockerfile
```

### 5.3 Frontend Design Principles

- Use reusable components.
- Keep feature-specific code within feature folders.
- Separate API calls from page components.
- Use TypeScript types for API data.
- Avoid duplicating business logic.
- Implement consistent loading and error handling.
- Protect restricted routes for usability, while relying on backend authorisation for actual security.

## 6. Backend Architecture

### 6.1 Responsibilities

The backend is responsible for:

- Authentication.
- Authorisation.
- Business logic.
- Input and output validation.
- Database access.
- Equipment management.
- Maintenance workflows.
- Reliability calculations.
- Reporting.
- AI orchestration.
- Machine-learning integration.
- Audit logging.

### 6.2 Backend Directory Structure

```text
backend/
|
├── app/
|   |
|   ├── main.py
|   |
|   ├── api/
|   |   └── v1/
|   |       ├── router.py
|   |       └── endpoints/
|   |
|   ├── core/
|   |   ├── config.py
|   |   ├── security.py
|   |   ├── permissions.py
|   |   └── logging.py
|   |
|   ├── models/
|   ├── schemas/
|   ├── repositories/
|   ├── services/
|   |
|   ├── analytics/
|   |   ├── downtime.py
|   |   ├── reliability.py
|   |   └── maintenance_metrics.py
|   |
|   ├── ai/
|   |   ├── assistant.py
|   |   ├── data_retrieval.py
|   |   ├── insights.py
|   |   ├── predictive_maintenance.py
|   |   └── explainability.py
|   |
|   └── utils/
|
├── migrations/
├── tests/
├── requirements.txt
├── alembic.ini
└── Dockerfile
```

### 6.3 Backend Layer Responsibilities

**API Layer**

Receives HTTP requests, validates inputs, checks authentication, and returns structured responses.

**Service Layer**

Contains application workflows and business rules.

**Repository Layer**

Handles database queries and persistence.

**Model Layer**

Defines relational database entities.

**Schema Layer**

Defines validated API request and response structures.

**Analytics Layer**

Calculates equipment and maintenance indicators.

**AI Layer**

Coordinates authorised data retrieval, analytical tools, and language-model interactions.

## 7. API Architecture

The application will expose a versioned REST API.

Base path:

```text
/api/v1
```

Planned endpoint groups:

| Module | Example endpoint |
|---|---|
| Authentication | `/auth/login` |
| Users | `/users` |
| Departments | `/departments` |
| Equipment | `/equipment` |
| Categories | `/equipment-categories` |
| Preventive maintenance | `/pm-schedules` |
| Maintenance records | `/maintenance-records` |
| Breakdowns | `/breakdowns` |
| Work orders | `/work-orders` |
| Downtime | `/downtime` |
| Inspections | `/inspections` |
| Calibration | `/calibrations` |
| Spare parts | `/spare-parts` |
| Lifecycle | `/lifecycle` |
| Reports | `/reports` |
| Notifications | `/notifications` |
| Analytics | `/analytics` |
| AI assistant | `/ai/assistant` |
| Audit logs | `/audit-logs` |

Endpoint names and request/response schemas MUST be finalised in the API implementation specification before frontend integration.

### 7.1 API Design Rules

- Use appropriate HTTP methods.
- Use consistent response structures.
- Return meaningful HTTP status codes.
- Validate requests with Pydantic.
- Apply server-side permissions.
- Use pagination for large collections.
- Document endpoints through OpenAPI.
- Avoid exposing internal database errors.

## 8. Database Architecture

PostgreSQL will be the primary persistent database.

SQLAlchemy will manage database interactions, and Alembic will manage schema migrations.

The database will contain entities for:

- Users and roles.
- Departments.
- Equipment categories.
- Equipment.
- Preventive maintenance schedules.
- Maintenance records.
- Breakdown reports.
- Work orders.
- Downtime records.
- Inspection and calibration records.
- Spare parts and transactions.
- Notifications.
- Audit logs.

The database design and relationship rules will be specified in `DATABASE_DESIGN.md`.

The database MUST be accessed through backend repositories and services, not directly from the browser.

## 9. Business Data Flow

### 9.1 Equipment Registration

```text
User
 |
 v
Equipment Form
 |
 v
Frontend Validation
 |
 v
FastAPI Equipment API
 |
 v
Backend Validation and Permissions
 |
 v
Equipment Service
 |
 v
Equipment Repository
 |
 v
PostgreSQL
 |
 v
API Response
 |
 v
Frontend Equipment List
```

### 9.2 Breakdown and Work Order

```text
Department Staff
 |
 v
Breakdown Report
 |
 v
Backend Validation
 |
 v
Breakdown Record
 |
 v
Engineer Review
 |
 v
Work Order Creation
 |
 v
Assignment and Investigation
 |
 v
Corrective Action Record
 |
 v
Completion and History
 |
 v
Downtime and Reliability Analytics
```

### 9.3 Preventive Maintenance

```text
Equipment
 |
 v
Preventive Maintenance Schedule
 |
 v
Due Date Monitoring
 |
 v
Upcoming / Overdue Identification
 |
 v
Authorised Engineer
 |
 v
Maintenance Record
 |
 v
Next Due Date
 |
 v
Equipment Maintenance History
```

## 10. Analytics Architecture

The analytics engine will use application records to calculate:

- Equipment availability.
- MTBF.
- MTTR.
- Total downtime.
- Breakdown frequency.
- Preventive maintenance completion rate.
- Maintenance workload.
- Equipment category performance.

Analytics calculations MUST be separated from presentation code.

The backend will expose validated analytics results through API endpoints.

Calculation definitions, observation windows, and edge cases MUST be documented and tested.

## 11. AI Architecture

### 11.1 AI Assistant

The AI assistant will follow a controlled retrieval and analysis process.

```text
User Question
     |
     v
Backend Authentication
     |
     v
Permission Check
     |
     v
Question Classification
     |
     v
Approved Data Retrieval
     |
     v
Deterministic Calculation
     |
     v
Structured Result
     |
     v
Language Model Explanation
     |
     v
Response Validation
     |
     v
User
```

The language model will explain results rather than independently inventing or calculating system statistics.

The assistant MUST NOT receive unrestricted database access.

### 11.2 Predictive Maintenance

The predictive maintenance component will:

1. Retrieve approved synthetic historical data.
2. Prepare features.
3. Validate data quality.
4. Train candidate models.
5. Evaluate model performance.
6. Generate experimental risk estimates.
7. Explain relevant model factors.
8. Display clear limitations.

Model training and inference MUST be separated from critical equipment-management workflows.

### 11.3 AI Provider Abstraction

The AI integration SHOULD use a provider abstraction so that the application is not tightly coupled to a single model provider.

API keys MUST remain on the backend and MUST never be exposed to frontend code or committed to GitHub.

The application MUST have a defined behaviour when an AI provider is unavailable.

## 12. Authentication and Security Architecture

The security architecture will include:

- Password hashing.
- Secure login and logout.
- Token or session-based authentication.
- Backend role-based permissions.
- Protected API endpoints.
- Server-side input validation.
- Secret management through environment configuration.
- HTTPS in deployed environments.
- Audit logging.
- Appropriate rate limiting.

Authentication strategy and token lifecycle MUST be selected during implementation.

## 13. Error Handling and Logging

The system MUST:

- Return consistent error responses.
- Avoid exposing stack traces to users.
- Log relevant backend failures.
- Record important administrative events.
- Display understandable frontend errors.
- Handle database connection failures.
- Handle unavailable AI services gracefully.

Logs MUST NOT unnecessarily expose credentials, secrets, or private data.

## 14. Deployment Architecture

The application will support local and cloud deployment.

### 14.1 Local Development

```text
Developer Computer
       |
       v
Docker Compose
       |
       +------ Frontend Container
       |
       +------ Backend Container
       |
       +------ PostgreSQL Container
```

The local environment MUST be reproducible using documented setup instructions.

### 14.2 Cloud Demonstration

The deployment may use separate services for:

- Frontend hosting.
- FastAPI backend.
- Managed PostgreSQL database.

The selected provider and configuration will be documented when deployment begins.

Secrets and database credentials MUST be configured through the hosting platform's secure environment settings.

## 15. Testing Architecture

### Backend

- Unit tests for business logic.
- API endpoint tests.
- Permission tests.
- Database integrity tests.
- Analytics calculation tests.
- AI retrieval and grounding tests.

### Frontend

- Component tests.
- Form validation tests.
- API integration tests.
- Navigation tests.
- Role-based interface tests.

### End-to-End

Important user journeys SHOULD include:

1. Login.
2. Equipment registration.
3. Preventive maintenance scheduling.
4. Breakdown reporting.
5. Work order completion.
6. Dashboard updates.
7. Report generation.
8. AI-assisted analytics.

## 16. Architecture Constraints

The following constraints are mandatory:

1. No direct frontend-to-database connection.
2. No unrestricted AI-to-database access.
3. No patient data in the initial project.
4. No live medical-device integration.
5. No microservices in the initial release.
6. No business rules implemented only in the frontend.
7. No hardcoded dashboard statistics.
8. No secrets committed to source control.
9. No untested reliability calculations.
10. No automatic equipment safety or return-to-service decisions.

## 17. Future Scalability

The architecture SHOULD allow future improvements such as:

- More hospital departments.
- Larger synthetic equipment inventories.
- Additional analytics.
- Additional AI providers.
- More equipment categories.
- Expanded reporting.
- Additional role types.

These improvements MUST NOT compromise the simplicity and maintainability of the initial architecture.

## 18. Document Status

Document: System Architecture  
Project: HEIMS  
Version: 1.0  
Status: Initial architectural baseline  
Depends on:
- PROJECT_OVERVIEW.md
- REQUIREMENTS.md
