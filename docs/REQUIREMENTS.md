
# HEIMS — Software Requirements Specification

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements for HEIMS (Hospital Equipment Intelligence & Management System).

It serves as the primary requirements reference for development, testing, integration, and project evaluation.

### 1.2 Scope

HEIMS is a full-stack web application for simulated hospital medical equipment management.

The system will support equipment inventory, preventive maintenance, corrective maintenance, work orders, downtime analysis, inspections, calibration tracking, spare parts, equipment lifecycle management, reporting, notifications, and AI-assisted insights.

All initial demonstration data must be synthetic.

### 1.3 Requirement Priorities

Requirements will use three priority levels:

- MUST: Required for the agreed project scope.
- SHOULD: Important, but can be implemented after essential functionality.
- COULD: Optional enhancement if time and resources permit.

## 2. User Roles and Permissions

### 2.1 System Administrator

The administrator MUST be able to:

- Create, update, deactivate, and manage user accounts.
- Assign user roles.
- Manage departments and system settings.
- Review audit logs.
- Configure system-wide settings.

### 2.2 Clinical Engineering Manager

The manager MUST be able to:

- View the overall equipment dashboard.
- Access equipment and maintenance records.
- Review breakdowns and work orders.
- Monitor maintenance performance.
- View downtime and reliability analytics.
- Generate reports.
- Review AI-generated operational insights.

### 2.3 Biomedical Engineer

The engineer MUST be able to:

- View and manage permitted equipment records.
- Create and update preventive maintenance schedules.
- Record maintenance activities.
- Report and investigate breakdowns.
- Create and update work orders.
- Record inspection and calibration information.
- Review equipment history.
- Manage permitted spare-part transactions.

### 2.4 Department Staff

Department staff MUST be able to:

- View permitted equipment information.
- Submit equipment breakdown reports.
- Submit maintenance requests.
- View the status of their submitted requests.

Department staff MUST NOT have unrestricted access to engineering administration functions.

### 2.5 Permission Enforcement

- Permissions MUST be checked on the backend.
- Hiding a frontend button MUST NOT be treated as sufficient access control.
- Users MUST only access information permitted by their roles.
- Important actions MUST be recorded in the audit log.

## 3. Functional Requirements

## FR-01: Authentication and User Management

The system MUST:

1. Provide a login interface.
2. Authenticate registered users.
3. Store passwords using secure password hashing.
4. Support role-based access control.
5. Allow administrators to manage accounts.
6. Prevent deactivated users from accessing protected functions.
7. Provide appropriate authentication error messages.
8. Protect authenticated API routes.
9. Record relevant account and permission changes.

SHOULD:
- Support secure password reset.
- Provide session expiration and logout.
- Include account security monitoring.

## FR-02: Executive Dashboard

The dashboard MUST display:

- Total registered equipment.
- Operational equipment count.
- Equipment out of service.
- Equipment under maintenance.
- Overdue preventive maintenance tasks.
- Open work orders.
- Reported breakdowns.
- Total recorded downtime.
- Equipment availability.
- Maintenance performance indicators.

The dashboard MUST:

1. Retrieve figures from actual application records.
2. Update when relevant records change.
3. Support appropriate filters.
4. Display understandable charts and summary cards.
5. Show meaningful empty and error states.

Dashboard figures MUST NOT be hardcoded demonstration values.

## FR-03: Equipment Inventory Management

The system MUST support:

1. Creating equipment records.
2. Viewing equipment records.
3. Updating permitted equipment information.
4. Searching equipment.
5. Filtering equipment by category, department, location, status, and criticality.
6. Sorting equipment records.
7. Viewing individual equipment profiles.
8. Viewing related maintenance and breakdown history.
9. Recording installation and commissioning information.
10. Tracking warranty and service-provider information.

Each equipment record SHOULD include:

- Unique asset ID.
- Equipment name.
- Equipment category.
- Manufacturer.
- Model.
- Serial number.
- Department.
- Physical location.
- Installation date.
- Commissioning date.
- Warranty expiry date.
- Supplier or service provider.
- Equipment criticality.
- Operational status.
- Acquisition cost, where available.
- Expected service life.
- Notes and relevant documents.

Rules:

- Asset ID MUST be unique.
- Required fields MUST be validated.
- Equipment MUST have a valid category.
- Retired equipment MUST remain available in historical records.
- Equipment MUST NOT be permanently deleted when referenced by historical maintenance records.

## FR-04: Preventive Maintenance Management

The system MUST support:

1. Creating preventive maintenance schedules.
2. Assigning schedules to equipment.
3. Defining maintenance frequency.
4. Recording planned maintenance dates.
5. Tracking upcoming and overdue maintenance.
6. Recording maintenance completion.
7. Recording maintenance observations.
8. Maintaining maintenance history.

Each preventive maintenance record SHOULD include:

- Equipment reference.
- Maintenance schedule.
- Planned date.
- Actual completion date.
- Assigned engineer.
- Maintenance type.
- Work performed.
- Findings.
- Outcome.
- Next due date.
- Supporting notes.

Rules:

- A completed maintenance activity MUST have a completion date.
- Overdue maintenance MUST be identified using schedule dates and completion status.
- Rescheduling MUST preserve relevant history.
- Maintenance completion MUST be attributable to an authorised user.

## FR-05: Corrective Maintenance and Work Orders

The system MUST support:

1. Recording equipment faults.
2. Creating corrective maintenance work orders.
3. Assigning engineers.
4. Tracking work order status.
5. Recording fault descriptions.
6. Recording investigation findings.
7. Recording corrective actions.
8. Recording parts used.
9. Recording work completion.
10. Maintaining work order history.

Work order statuses:

- Open
- Assigned
- In Progress
- On Hold
- Completed
- Cancelled

Each work order SHOULD include:

- Work order number.
- Equipment reference.
- Breakdown reference, if applicable.
- Priority.
- Fault description.
- Reported date.
- Assigned engineer.
- Status.
- Investigation findings.
- Corrective action.
- Parts used.
- Completion date.
- Resolution summary.

Rules:

- Every work order MUST have a unique identifier.
- Completed work orders MUST include a resolution summary and completion date.
- Status changes MUST be recorded in history.
- A cancelled work order MUST retain its historical record.

## FR-06: Breakdown Reporting

The system MUST support:

1. Reporting a breakdown.
2. Linking the report to an equipment record.
3. Recording fault descriptions.
4. Recording the reported date and time.
5. Recording the reporting department or user.
6. Assigning priority.
7. Tracking investigation status.
8. Linking relevant work orders.

Breakdown reports SHOULD include:

- Breakdown reference.
- Equipment reference.
- Fault category.
- Description.
- Reported by.
- Reported date and time.
- Priority.
- Initial equipment status.
- Investigation findings.
- Related work order.

## FR-07: Downtime and Reliability Analytics

The system MUST calculate and present:

- Equipment downtime.
- Equipment availability.
- Mean Time Between Failures (MTBF).
- Mean Time To Repair (MTTR).
- Breakdown frequency.
- Maintenance performance.

The system MUST:

1. Use recorded dates and times.
2. Handle equipment with no breakdown history.
3. Prevent invalid or negative downtime intervals.
4. Avoid double-counting overlapping downtime periods.
5. Distinguish open downtime from completed downtime.
6. Clearly document calculation assumptions.
7. Allow filtering by equipment, department, category, and date range.

Initial calculation conventions:

**MTTR**

Total completed corrective repair duration divided by the number of completed repair events.

**MTBF**

Accumulated operating time between qualifying failures divided by the number of qualifying failure intervals.

**Availability**

Operating time divided by total eligible observation time, multiplied by 100.

The exact event-counting and observation-window rules MUST be documented before implementation. Metrics MUST use consistent definitions and time boundaries.

## FR-08: Inspection and Calibration Tracking

The system MUST support:

- Recording inspection activities.
- Recording inspection dates.
- Recording inspection outcomes.
- Tracking calibration due dates.
- Recording calibration history.
- Identifying overdue inspections and calibration activities.
- Linking inspection records to equipment.

Records SHOULD include:

- Equipment reference.
- Inspection or calibration type.
- Date performed.
- Due date.
- Responsible person.
- Result.
- Observations.
- Reference documentation.

The system MUST NOT claim to certify equipment safety or calibration validity.

## FR-09: Spare Parts Management

The system MUST support:

- Creating spare-part records.
- Recording part identifiers.
- Recording descriptions.
- Recording available quantities.
- Recording minimum stock levels.
- Recording stock additions.
- Recording stock usage.
- Linking spare-part usage to work orders.

The system SHOULD identify low-stock items.

Stock transactions MUST be traceable. Stock quantities MUST NOT become negative through invalid transactions.

## FR-10: Equipment Lifecycle Management

The system MUST support tracking relevant lifecycle stages:

- Planned acquisition.
- Procurement.
- Received.
- Installed.
- Commissioned.
- Operational.
- Under maintenance.
- Decommissioned.
- Retired.

The system SHOULD maintain:

- Acquisition date.
- Purchase cost.
- Warranty period.
- Installation date.
- Commissioning date.
- Service history.
- Lifecycle status.
- Retirement date.
- Retirement reason.

Historical information MUST be retained after retirement.

## FR-11: Reports and Documentation

The system MUST support viewing and generating reports for:

- Equipment inventory.
- Preventive maintenance.
- Corrective maintenance.
- Breakdown history.
- Work orders.
- Downtime.
- Reliability indicators.
- Inspections and calibration.
- Spare parts.
- Equipment lifecycle.

SHOULD:
- Support CSV exports.
- Support PDF reports.
- Include report generation dates and filter criteria.
- Respect user permissions during report generation.

## FR-12: Notifications and Alerts

The system SHOULD generate notifications for:

- Upcoming preventive maintenance.
- Overdue preventive maintenance.
- Upcoming calibration.
- Overdue inspection.
- New breakdown reports.
- Work order assignment.
- Work order status changes.
- Low spare-part stock.

Notifications MUST be based on application records and MUST not be represented as real-time device alarms.

## FR-13: AI-Assisted Insights

The system MUST provide an AI-assisted interface for asking questions about authorised HEIMS data.

Example questions:

- Which equipment has the highest downtime?
- Which equipment has repeated breakdowns?
- How many preventive maintenance tasks are overdue?
- Which department has the highest maintenance workload?

Requirements:

1. The assistant MUST retrieve relevant information from authorised application data.
2. Numerical results MUST be calculated using application queries or deterministic analytics.
3. The language model MUST NOT invent numerical values.
4. The assistant MUST respect the user's access permissions.
5. The assistant MUST communicate uncertainty and missing data.
6. AI responses MUST be clearly distinguished from verified records.
7. AI MUST NOT modify equipment or maintenance records without an explicit, separately authorised workflow.

The initial assistant SHOULD be read-only.

## FR-14: Predictive Maintenance

The project SHOULD include an experimental predictive maintenance module.

Potential model inputs:

- Equipment age.
- Breakdown frequency.
- Historical repair intervals.
- Downtime.
- Equipment category.
- Preventive maintenance frequency.
- Historical maintenance information.

Requirements:

1. Define a meaningful prediction target.
2. Generate and document synthetic training data.
3. Prevent data leakage.
4. Use suitable training and evaluation splits.
5. Compare appropriate baseline and candidate models.
6. Evaluate class imbalance where applicable.
7. Report suitable performance metrics.
8. Provide explainability for model outputs.
9. Clearly label all predictions as experimental.

The system MUST NOT automatically schedule repairs, authorise maintenance decisions, or declare equipment unsafe based on a model prediction.

## FR-15: Audit Logs

The system MUST record relevant events, including:

- User creation and deactivation.
- Role and permission changes.
- Equipment record creation and modification.
- Maintenance record changes.
- Breakdown reporting.
- Work order status changes.
- Spare-part transactions.
- Important administrative actions.

Audit records SHOULD include:

- User.
- Action.
- Affected record.
- Timestamp.
- Relevant change summary.

Audit records MUST be protected from ordinary user modification.

## FR-16: Search and Filtering

The application SHOULD provide consistent search, sorting, and filtering across major modules.

Search results MUST respect user permissions.

## 4. Non-Functional Requirements

### NFR-01: Usability

- The interface MUST be understandable to intended users.
- Common workflows SHOULD require minimal unnecessary navigation.
- Forms MUST provide clear validation feedback.
- Tables MUST support useful search and filtering.

### NFR-02: Performance

- Common application operations SHOULD respond promptly under the simulated demonstration workload.
- Database queries SHOULD avoid unnecessary repeated requests.
- Pagination SHOULD be used for large result sets.
- Dashboard calculations SHOULD be efficient.

### NFR-03: Security

- Passwords MUST be securely hashed.
- Authentication MUST protect restricted resources.
- Role checks MUST be enforced server-side.
- Inputs MUST be validated.
- Secrets MUST NOT be committed to GitHub.
- Sensitive actions MUST be audited.

### NFR-04: Reliability

- Errors MUST be handled gracefully.
- Database relationships MUST preserve data integrity.
- Invalid transactions MUST be rejected.
- The system MUST provide useful loading, empty, and error states.

### NFR-05: Maintainability

- Frontend and backend code MUST be modular.
- Database migrations MUST be version-controlled.
- API contracts MUST be documented.
- Important business logic MUST be tested.
- Configuration MUST be separated from application code.

### NFR-06: Compatibility

- The application MUST support modern desktop browsers.
- The interface SHOULD adapt to tablets and mobile screens.

### NFR-07: Accessibility

- Forms MUST have understandable labels.
- Interactive controls MUST be keyboard accessible.
- Text and interface elements SHOULD maintain suitable contrast.
- Charts SHOULD have accessible supporting descriptions.

### NFR-08: Testability

- Critical business logic MUST have automated tests.
- API endpoints MUST have appropriate tests.
- Frontend workflows MUST have component and integration tests.
- Important end-to-end user journeys SHOULD be tested.

## 5. Data Requirements

### 5.1 Data Sources

The initial system MUST use synthetic data.

Potential data sources for later educational analysis include:

- Public manufacturer manuals.
- Publicly available medical equipment documentation.
- Public datasets with suitable licensing.
- Artificially generated maintenance records.

### 5.2 Data Integrity

- Equipment identifiers MUST be unique.
- Related records MUST reference valid parent records.
- Dates MUST be logically consistent.
- Maintenance records MUST reference valid equipment.
- Work orders MUST retain traceable history.
- Spare-part transactions MUST preserve inventory consistency.

### 5.3 Data Privacy

No patient-identifiable information or confidential hospital data will be used.

## 6. User Interface Requirements

The interface SHOULD provide:

- Modern dashboard layout.
- Consistent navigation.
- Sidebar navigation on larger screens.
- Responsive layouts.
- Clear equipment status indicators.
- Reusable tables and forms.
- Consistent visual components.
- Charts with understandable labels.
- Appropriate loading and error feedback.

The visual design will use a professional Clinical Engineering / healthcare technology management aesthetic.

## 7. Acceptance Criteria

The project will be evaluated using the following criteria:

1. Users can authenticate and access permitted modules.
2. Administrators can manage user accounts and roles.
3. Equipment records can be created, viewed, updated, searched, and filtered.
4. Preventive maintenance schedules can be managed.
5. Breakdowns and work orders can be recorded and tracked.
6. Equipment history is accessible.
7. Downtime and reliability metrics are calculated consistently.
8. Inspections and calibration records can be maintained.
9. Spare-part transactions preserve valid stock quantities.
10. Lifecycle records are traceable.
11. Reports use actual stored data.
12. Notifications reflect configured application events.
13. AI answers are grounded in authorised system records.
14. Predictive maintenance results are evaluated and labelled experimental.
15. Audit logs capture relevant events.
16. Automated tests cover critical functionality.
17. Documentation supports installation and use.
18. The application can be demonstrated locally and online.

## 8. Scope Exclusions

The initial project will NOT:

- Integrate with live medical devices.
- Control or configure medical equipment.
- Connect to patient monitoring systems.
- Store patient medical records.
- Make clinical diagnoses or treatment recommendations.
- Certify medical equipment safety.
- Automatically approve equipment for clinical use.
- Replace manufacturer service manuals or hospital procedures.
- Replace qualified biomedical engineering personnel.

## 9. Requirements Change Management

New features and changes MUST be reviewed against:

- Project objectives.
- Clinical Engineering relevance.
- Technical feasibility.
- Safety and privacy boundaries.
- Development effort.
- Testing requirements.

The project owner must approve significant scope changes before implementation.

## 10. Document Status

Document: Software Requirements Specification  
Project: HEIMS  
Version: 1.0  
Status: Initial baseline  
Purpose: Primary functional and non-functional requirements reference
