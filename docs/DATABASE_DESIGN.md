
# HEIMS — Database Design and Data Model

## 1. Introduction

This document defines the relational database design for HEIMS (Hospital Equipment Intelligence & Management System).

The database will use PostgreSQL and SQLAlchemy. Alembic will manage schema migrations.

The design establishes the tables, relationships, constraints, and data-integrity rules required to support hospital equipment management.

All initial demonstration records will be synthetic.

## 2. Database Design Objectives

The database must:

1. Maintain a centralised medical equipment inventory.
2. Connect equipment to its department and category.
3. Maintain preventive maintenance schedules and records.
4. Record breakdowns and corrective maintenance.
5. Track work orders and their status history.
6. Calculate equipment downtime and reliability.
7. Maintain inspection and calibration histories.
8. Track spare parts and stock transactions.
9. Maintain equipment lifecycle information.
10. Support reports and AI-assisted analytics.
11. Enforce data integrity.
12. Maintain an auditable history of important activities.

## 3. Database Technology

| Component | Technology |
|---|---|
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migration tool | Alembic |
| Backend framework | FastAPI |
| Validation | Pydantic |
| Analytics | Pandas and NumPy |

The database will use relational tables, primary keys, foreign keys, unique constraints, indexes, and appropriate data types.

## 4. Database Naming Conventions

The following conventions will be used:

- Table names: lowercase plural snake_case.
- Column names: lowercase snake_case.
- Primary keys: `id`.
- Foreign keys: `<referenced_table_singular>_id`.
- Timestamps: timezone-aware PostgreSQL timestamps.
- Boolean columns: descriptive names such as `is_active`.
- Monetary values: fixed-precision numeric fields.
- Status fields: controlled values validated by the backend and, where appropriate, database constraints.

All primary keys will initially use UUID values.

This allows records to have globally unique identifiers without depending on sequential integer IDs.

## 5. Core Database Entities

The database will contain the following major groups.

### 5.1 Organisation and Access Management

- users
- roles
- user_roles
- departments

### 5.2 Equipment Management

- equipment_categories
- equipment
- equipment_documents
- equipment_lifecycle_events

### 5.3 Maintenance Management

- pm_schedules
- maintenance_records
- breakdown_reports
- work_orders
- work_order_status_history
- downtime_records

### 5.4 Inspection and Calibration

- inspection_records
- calibration_records

### 5.5 Spare Parts Management

- spare_parts
- spare_part_transactions
- work_order_parts

### 5.6 Notifications and Auditing

- notifications
- audit_logs

Additional supporting tables may be introduced when justified by a specific requirement.

## 6. Entity Descriptions

### 6.1 users

Stores application user information.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| full_name | VARCHAR(150) | User's name |
| email | VARCHAR(255) | Unique login email |
| password_hash | TEXT | Secure password hash |
| is_active | BOOLEAN | Account status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

Rules:
- Email must be unique.
- Passwords must never be stored in plain text.
- Deactivated accounts cannot access protected resources.

### 6.2 roles

Stores available application roles.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(50) | Unique role name |
| description | TEXT | Role description |

Initial roles:

- Administrator
- Clinical Engineering Manager
- Biomedical Engineer
- Department Staff

### 6.3 user_roles

Associates users with roles.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Foreign key to users |
| role_id | UUID | Foreign key to roles |
| assigned_at | TIMESTAMPTZ | Assignment time |
| assigned_by | UUID | Assigning user |

The combination of `user_id` and `role_id` must be unique.

### 6.4 departments

Stores simulated hospital departments.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(120) | Department name |
| code | VARCHAR(30) | Unique department code |
| location | VARCHAR(150) | Department location |
| is_active | BOOLEAN | Department status |

Example departments:

- Intensive Care Unit
- Emergency Department
- Operating Theatre
- Cardiology
- Radiology
- Laboratory
- General Ward
- Neonatal Intensive Care Unit

### 6.5 equipment_categories

Stores medical equipment categories.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(120) | Category name |
| description | TEXT | Category description |

Example categories:

- Patient Monitoring
- Infusion Pumps
- Ventilators
- Defibrillators
- ECG Equipment
- Imaging Equipment
- Laboratory Equipment
- Anaesthesia Equipment
- Sterilisation Equipment

### 6.6 equipment

The central equipment inventory table.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| asset_id | VARCHAR(50) | Unique hospital asset ID |
| name | VARCHAR(150) | Equipment name |
| category_id | UUID | Equipment category |
| department_id | UUID | Assigned department |
| manufacturer | VARCHAR(150) | Manufacturer |
| model | VARCHAR(150) | Model |
| serial_number | VARCHAR(150) | Serial number |
| location | VARCHAR(150) | Physical location |
| criticality | VARCHAR(30) | Equipment criticality |
| status | VARCHAR(40) | Operational status |
| installation_date | DATE | Installation date |
| commissioning_date | DATE | Commissioning date |
| warranty_expiry_date | DATE | Warranty expiry |
| purchase_cost | NUMERIC(14,2) | Acquisition cost |
| expected_service_life_years | INTEGER | Expected service life |
| supplier | VARCHAR(200) | Supplier or service provider |
| notes | TEXT | Additional information |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |
| retired_at | TIMESTAMPTZ | Retirement timestamp |

Initial equipment statuses:

- Operational
- Under Maintenance
- Out of Service
- Awaiting Parts
- Awaiting Authorised Service
- Retired

Initial criticality levels:

- Low
- Medium
- High
- Critical

Rules:

- Asset ID must be unique.
- Equipment must reference a valid category.
- Department references must be valid when assigned.
- Retired equipment must remain in the database.
- Equipment with historical records must not be hard-deleted.

### 6.7 equipment_documents

Stores references to equipment-related documents.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| document_name | VARCHAR(200) | Document name |
| document_type | VARCHAR(80) | Document category |
| file_path | TEXT | Stored file reference |
| uploaded_by | UUID | User reference |
| uploaded_at | TIMESTAMPTZ | Upload time |

Only permitted document types should be accepted.

Uploaded files must be validated and securely stored. The database should store file metadata and storage references rather than unnecessarily storing large files directly.

### 6.8 equipment_lifecycle_events

Stores historical lifecycle events.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| event_type | VARCHAR(60) | Lifecycle event |
| event_date | TIMESTAMPTZ | Event time |
| description | TEXT | Event details |
| recorded_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Record creation |

Example events:

- Procurement
- Received
- Installed
- Commissioned
- Relocated
- Decommissioned
- Retired

Lifecycle history should be retained rather than overwritten.

## 7. Maintenance Tables

### 7.1 pm_schedules

Stores preventive maintenance schedules.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| schedule_name | VARCHAR(150) | Schedule description |
| frequency_value | INTEGER | Frequency interval |
| frequency_unit | VARCHAR(20) | Days, weeks, months |
| start_date | DATE | Schedule start |
| next_due_date | DATE | Next scheduled date |
| assigned_user_id | UUID | Assigned engineer |
| is_active | BOOLEAN | Schedule status |
| created_at | TIMESTAMPTZ | Creation time |

Rules:

- Equipment must exist.
- Frequency must be positive.
- Next due date must be logically valid.
- Deactivated schedules must remain available for history.

### 7.2 maintenance_records

Stores completed and recorded maintenance activities.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| pm_schedule_id | UUID | Optional PM schedule |
| work_order_id | UUID | Optional work order |
| maintenance_type | VARCHAR(40) | Preventive or corrective |
| performed_by | UUID | Responsible user |
| started_at | TIMESTAMPTZ | Start time |
| completed_at | TIMESTAMPTZ | Completion time |
| findings | TEXT | Observations |
| work_performed | TEXT | Recorded work |
| outcome | VARCHAR(50) | Activity outcome |
| next_due_date | DATE | Next due date |
| created_at | TIMESTAMPTZ | Record creation |

Rules:

- Equipment reference must be valid.
- Completion time cannot precede start time.
- Completed activities require an outcome.
- A maintenance record must not be presented as proof of certified equipment safety.

### 7.3 breakdown_reports

Stores equipment breakdown reports.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| reported_by | UUID | Reporting user |
| department_id | UUID | Reporting department |
| fault_category | VARCHAR(100) | Fault category |
| description | TEXT | Fault description |
| priority | VARCHAR(30) | Report priority |
| reported_at | TIMESTAMPTZ | Report time |
| status | VARCHAR(40) | Investigation status |
| findings | TEXT | Investigation findings |
| created_at | TIMESTAMPTZ | Creation time |

Rules:

- Equipment reference must be valid.
- Reported time is required.
- Reports must remain available after resolution.
- Breakdown records must not be silently deleted.

### 7.4 work_orders

Stores corrective maintenance and other engineering work orders.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| work_order_number | VARCHAR(50) | Unique work order number |
| equipment_id | UUID | Equipment reference |
| breakdown_id | UUID | Optional breakdown reference |
| assigned_to | UUID | Assigned engineer |
| created_by | UUID | Creating user |
| priority | VARCHAR(30) | Work priority |
| status | VARCHAR(40) | Work order status |
| description | TEXT | Work description |
| investigation_findings | TEXT | Investigation findings |
| corrective_action | TEXT | Recorded corrective action |
| resolution_summary | TEXT | Completion summary |
| opened_at | TIMESTAMPTZ | Creation time |
| completed_at | TIMESTAMPTZ | Completion time |
| created_at | TIMESTAMPTZ | Record creation |
| updated_at | TIMESTAMPTZ | Last update |

Initial statuses:

- Open
- Assigned
- In Progress
- On Hold
- Completed
- Cancelled

Rules:

- Work order number must be unique.
- Equipment must exist.
- Completion time must not precede opening time.
- Completed work orders require a resolution summary.
- Status changes must be recorded separately.

### 7.5 work_order_status_history

Maintains the historical status changes of work orders.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| work_order_id | UUID | Work order reference |
| previous_status | VARCHAR(40) | Previous status |
| new_status | VARCHAR(40) | New status |
| changed_by | UUID | User reference |
| changed_at | TIMESTAMPTZ | Change timestamp |
| comments | TEXT | Optional explanation |

This table allows the system to trace the work order lifecycle.

## 8. Downtime Data Model

### 8.1 downtime_records

Stores equipment downtime intervals.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| breakdown_id | UUID | Optional breakdown reference |
| work_order_id | UUID | Optional work order reference |
| started_at | TIMESTAMPTZ | Downtime start |
| ended_at | TIMESTAMPTZ | Downtime end |
| reason | TEXT | Downtime explanation |
| recorded_by | UUID | User reference |
| created_at | TIMESTAMPTZ | Creation time |

Rules:

- Equipment must exist.
- End time must be later than start time.
- A null end time represents an open downtime interval.
- Open intervals must not be treated as completed downtime.
- Overlapping intervals for the same equipment must not be double-counted in analytics.
- A downtime interval must have a documented reason or source event.

A breakdown does not automatically prove that equipment was unavailable. The downtime interval must be recorded or explicitly confirmed through the appropriate workflow.

## 9. Inspection and Calibration Tables

### 9.1 inspection_records

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| inspection_type | VARCHAR(100) | Inspection category |
| performed_by | UUID | Responsible user |
| inspection_date | TIMESTAMPTZ | Inspection time |
| next_due_date | DATE | Next due date |
| result | VARCHAR(50) | Recorded outcome |
| observations | TEXT | Findings |
| created_at | TIMESTAMPTZ | Creation time |

### 9.2 calibration_records

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| equipment_id | UUID | Equipment reference |
| performed_by | UUID | Responsible user |
| calibration_date | TIMESTAMPTZ | Calibration date |
| next_due_date | DATE | Next due date |
| calibration_type | VARCHAR(100) | Calibration category |
| recorded_result | VARCHAR(100) | Recorded outcome |
| reference_document | TEXT | Supporting reference |
| notes | TEXT | Additional information |
| created_at | TIMESTAMPTZ | Creation time |

Calibration records in HEIMS are administrative tracking records. The application does not certify calibration validity.

## 10. Spare Parts Tables

### 10.1 spare_parts

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| part_number | VARCHAR(100) | Unique part identifier |
| name | VARCHAR(150) | Part name |
| description | TEXT | Description |
| manufacturer | VARCHAR(150) | Manufacturer |
| quantity_available | INTEGER | Current stock |
| minimum_stock_level | INTEGER | Minimum stock |
| unit_cost | NUMERIC(12,2) | Unit cost |
| storage_location | VARCHAR(150) | Storage location |
| is_active | BOOLEAN | Part status |

### 10.2 spare_part_transactions

Records stock movements.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| spare_part_id | UUID | Spare-part reference |
| transaction_type | VARCHAR(30) | Stock in or stock out |
| quantity | INTEGER | Transaction quantity |
| work_order_id | UUID | Optional work order |
| performed_by | UUID | User reference |
| transaction_date | TIMESTAMPTZ | Transaction time |
| notes | TEXT | Explanation |

Rules:

- Transaction quantity must be positive.
- Stock-out transactions must not exceed available stock.
- Stock changes must be traceable.
- Transactions must not be silently deleted.

### 10.3 work_order_parts

Associates spare parts with work orders.

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| work_order_id | UUID | Work order reference |
| spare_part_id | UUID | Spare-part reference |
| quantity_used | INTEGER | Quantity used |
| unit_cost_at_use | NUMERIC(12,2) | Cost at transaction time |

The work order and spare-part references must be valid.

## 11. Notifications and Audit Tables

### 11.1 notifications

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Recipient |
| title | VARCHAR(200) | Notification title |
| message | TEXT | Notification content |
| notification_type | VARCHAR(60) | Notification category |
| related_entity_type | VARCHAR(80) | Related record type |
| related_entity_id | UUID | Related record ID |
| is_read | BOOLEAN | Read status |
| created_at | TIMESTAMPTZ | Creation time |

### 11.2 audit_logs

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Acting user |
| action | VARCHAR(100) | Action performed |
| entity_type | VARCHAR(100) | Affected entity |
| entity_id | UUID | Affected record |
| change_summary | JSONB | Relevant change details |
| ip_address | INET | Request IP, if appropriate |
| created_at | TIMESTAMPTZ | Event timestamp |

Audit logs must be protected against modification by ordinary application users.

Audit logging must avoid storing passwords, tokens, and unnecessary sensitive information.

## 12. Entity Relationships

The main relationships are:

- One role can be assigned to many users through user_roles.
- One user can have multiple roles.
- One department can contain many equipment records.
- One equipment category can contain many equipment records.
- One equipment item can have many maintenance records.
- One equipment item can have many PM schedules.
- One equipment item can have many breakdown reports.
- One equipment item can have many work orders.
- One breakdown report can be associated with multiple work orders when justified.
- One work order can have many status-history records.
- One equipment item can have many downtime records.
- One equipment item can have many inspection records.
- One equipment item can have many calibration records.
- One work order can use multiple spare parts.
- One spare part can be associated with multiple work orders.
- One spare part can have many stock transactions.
- One user can receive many notifications.
- One user can create many audit events.

## 13. Simplified Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : assigned
    ROLES ||--o{ USER_ROLES : contains
    DEPARTMENTS ||--o{ EQUIPMENT : contains
    EQUIPMENT_CATEGORIES ||--o{ EQUIPMENT : classifies
    EQUIPMENT ||--o{ PM_SCHEDULES : has
    EQUIPMENT ||--o{ MAINTENANCE_RECORDS : receives
    EQUIPMENT ||--o{ BREAKDOWN_REPORTS : experiences
    EQUIPMENT ||--o{ WORK_ORDERS : has
    BREAKDOWN_REPORTS ||--o{ WORK_ORDERS : generates
    WORK_ORDERS ||--o{ WORK_ORDER_STATUS_HISTORY : tracks
    EQUIPMENT ||--o{ DOWNTIME_RECORDS : experiences
    EQUIPMENT ||--o{ INSPECTION_RECORDS : undergoes
    EQUIPMENT ||--o{ CALIBRATION_RECORDS : undergoes
    WORK_ORDERS ||--o{ WORK_ORDER_PARTS : uses
    SPARE_PARTS ||--o{ WORK_ORDER_PARTS : supplies
    SPARE_PARTS ||--o{ SPARE_PART_TRANSACTIONS : tracks
    EQUIPMENT ||--o{ EQUIPMENT_LIFECYCLE_EVENTS : records
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ AUDIT_LOGS : creates
```

The diagram is a simplified logical overview. The actual database schema will also contain the foreign keys, timestamps, constraints, and supporting fields defined in this document.

## 14. Data Integrity Rules

The following rules are mandatory:

1. Every equipment record must have a unique asset ID.
2. Every equipment record must reference a valid category.
3. All foreign keys must reference valid records.
4. Required fields must not be null.
5. Dates and timestamps must be logically consistent.
6. Completed work orders must have completion information.
7. Maintenance records must have valid equipment references.
8. Downtime intervals must have valid time boundaries.
9. Open downtime intervals must be handled separately in calculations.
10. Spare-part stock must not become negative.
11. Historical records must be preserved.
12. Audit records must not be editable by ordinary users.

Database constraints should enforce rules that can be reliably represented at database level. More complex workflow rules must also be validated by backend services.

## 15. Indexing Strategy

Indexes SHOULD be considered for:

- equipment.asset_id
- equipment.category_id
- equipment.department_id
- equipment.status
- equipment.serial_number
- breakdown_reports.equipment_id
- breakdown_reports.reported_at
- work_orders.equipment_id
- work_orders.status
- work_orders.assigned_to
- work_orders.opened_at
- downtime_records.equipment_id
- downtime_records.started_at
- maintenance_records.equipment_id
- maintenance_records.completed_at
- pm_schedules.next_due_date
- notifications.user_id
- audit_logs.created_at

Unique indexes or constraints must enforce unique identifiers such as asset IDs, email addresses, work order numbers, and spare-part numbers.

Indexes should be added based on expected query patterns and reviewed using database query performance measurements.

## 16. Reliability Analytics Data Rules

Reliability indicators will be derived from equipment history and downtime records.

The system must document the exact definitions used.

### 16.1 MTTR

Mean Time To Repair:

Total completed corrective repair duration divided by the number of completed qualifying repair events.

### 16.2 MTBF

Mean Time Between Failures:

Total qualifying operating time between failures divided by the number of qualifying failure intervals.

### 16.3 Availability

Availability:

Operating time divided by eligible observation time, multiplied by 100.

The implementation must define:

- Observation period.
- Eligible equipment time.
- Qualifying failure events.
- Treatment of planned maintenance.
- Treatment of overlapping downtime.
- Treatment of open downtime intervals.
- Treatment of equipment without failure history.

The dashboard must not display misleading metrics when insufficient data is available.

## 17. Database Security

The database implementation must:

- Use secure credentials.
- Keep credentials outside source code.
- Restrict database access to the backend.
- Apply appropriate user permissions.
- Use parameterised queries through the ORM.
- Validate data before persistence.
- Protect audit history.
- Use secure connections in deployed environments.
- Maintain backups according to the deployment plan.

## 18. Migration Strategy

Alembic will manage database schema changes.

Rules:

1. Every schema change must have a migration.
2. Migrations must be committed to GitHub.
3. Migration history must remain consistent.
4. Destructive schema changes require careful review.
5. Development seed data must be reproducible.
6. Production database credentials must never be included in migration files.

## 19. Synthetic Data Strategy

The initial demonstration dataset will represent a simulated 200-bed general hospital.

The dataset SHOULD include:

- Multiple departments.
- Multiple equipment categories.
- Approximately 200–300 equipment records.
- Equipment with varied ages and statuses.
- Preventive maintenance schedules.
- Completed and overdue maintenance records.
- Breakdown reports.
- Work orders with different statuses.
- Completed and open downtime intervals.
- Inspection and calibration histories.
- Spare-part inventory and transactions.

The dataset must be internally consistent.

Synthetic records must be labelled as simulated. They must never be presented as real hospital records.

## 20. Database Implementation Principles

1. Use UUID primary keys.
2. Use foreign keys to maintain relationships.
3. Use transactions for operations involving multiple related records.
4. Use database constraints for important integrity rules.
5. Keep business logic in backend services.
6. Use SQLAlchemy models for database mapping.
7. Use Pydantic schemas for API validation.
8. Use Alembic for migrations.
9. Test complex database workflows.
10. Preserve historical records.

## 21. Document Status

Document: Database Design and Data Model  
Project: HEIMS  
Version: 1.0  
Status: Initial database design baseline  

Dependencies:
- PROJECT_OVERVIEW.md
- REQUIREMENTS.md
- SYSTEM_ARCHITECTURE.md
