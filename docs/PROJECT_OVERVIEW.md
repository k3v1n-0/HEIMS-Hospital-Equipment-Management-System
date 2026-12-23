
# HEIMS — Hospital Equipment Intelligence & Management System

## 1. Project Overview

HEIMS (Hospital Equipment Intelligence & Management System) is a full-stack web application designed to support the management, maintenance, monitoring, and lifecycle tracking of medical equipment in hospitals.

The system provides a centralised platform for Clinical Engineering and Biomedical Engineering departments to manage equipment information, preventive maintenance, corrective maintenance, breakdowns, work orders, inspections, downtime, spare parts, and equipment performance.

HEIMS will also incorporate AI-assisted operational insights and experimental predictive analytics to help users understand equipment-related trends and identify potential maintenance concerns.

**Project tagline:** A smarter approach to hospital medical equipment management.

## 2. Problem Statement

Hospitals depend on medical equipment to deliver safe and effective healthcare. Managing this equipment involves several interconnected responsibilities:

- Maintaining accurate equipment inventories.
- Scheduling and documenting preventive maintenance.
- Recording equipment breakdowns and corrective actions.
- Tracking equipment downtime and availability.
- Monitoring inspection and calibration schedules.
- Managing spare parts and service history.
- Maintaining equipment lifecycle records.
- Generating reports for operational decision-making.

When these activities are recorded across disconnected spreadsheets or manual records, it can become difficult to maintain a complete and consistent view of equipment performance.

HEIMS aims to bring these workflows together in one structured digital platform.

## 3. Project Objectives

The main objectives are to:

1. Develop a centralised medical equipment inventory.
2. Support preventive maintenance planning and tracking.
3. Record breakdowns, corrective maintenance, and work orders.
4. Monitor equipment downtime and operational availability.
5. Calculate equipment reliability indicators.
6. Track inspections, calibration, spare parts, and lifecycle information.
7. Generate useful operational reports and dashboards.
8. Integrate AI-assisted analysis grounded in system data.
9. Explore predictive maintenance using appropriately evaluated models.
10. Demonstrate how software, data analytics, and AI can support Clinical Engineering workflows.

## 4. Intended Environment

The initial demonstration environment will represent a simulated 200-bed general hospital.

All equipment records, maintenance histories, breakdowns, work orders, and operational data will be synthetic.

The system is intended for educational, research, and portfolio demonstration purposes. It is not initially intended for direct deployment in a real hospital.

## 5. Target Users

### 5.1 Biomedical Engineer

Responsible for:
- Managing equipment inventory.
- Reviewing equipment history.
- Planning preventive maintenance.
- Recording maintenance activities.
- Managing breakdown reports and work orders.
- Reviewing equipment performance.

### 5.2 Clinical Engineering Manager

Responsible for:
- Monitoring department-wide equipment performance.
- Reviewing maintenance performance.
- Analysing downtime and reliability.
- Reviewing reports and operational trends.
- Monitoring staff activities and workflows.

### 5.3 Department Staff

Responsible for:
- Reporting equipment breakdowns.
- Viewing relevant equipment information.
- Submitting maintenance requests.
- Tracking submitted requests.

### 5.4 System Administrator

Responsible for:
- Managing users and roles.
- Configuring system settings.
- Managing access permissions.
- Reviewing audit logs.

## 6. Core System Modules

HEIMS will contain twelve major modules.

1. Executive Dashboard
2. Equipment Inventory Management
3. Preventive Maintenance Management
4. Corrective Maintenance and Work Orders
5. Downtime and Reliability Analytics
6. Inspection and Calibration Tracking
7. Spare Parts Management
8. Equipment Lifecycle Management
9. Reports and Documentation
10. Notifications and Alerts
11. AI-Assisted Insights
12. User Management, Permissions, and Audit Logs

Detailed functional requirements will be defined in `REQUIREMENTS.md`.

## 7. Equipment Management Scope

Each equipment record should support relevant information such as:

- Unique asset identification number.
- Equipment name and category.
- Manufacturer and model.
- Serial number.
- Hospital department and location.
- Installation and commissioning dates.
- Warranty information.
- Supplier or service provider.
- Equipment criticality.
- Operational status.
- Maintenance history.
- Inspection and calibration history.
- Associated documents.

Initial equipment categories may include:

- Patient monitoring equipment.
- Infusion and syringe pumps.
- Ventilators.
- Defibrillators.
- Electrocardiographs.
- Imaging equipment.
- Laboratory equipment.
- Anaesthesia equipment.
- Sterilisation equipment.
- Other hospital medical devices.

## 8. Equipment Status Definitions

The system will support the following equipment statuses:

- Operational
- Under Maintenance
- Out of Service
- Awaiting Parts
- Awaiting Authorised Service
- Retired

Status changes should be recorded with appropriate timestamps and audit information.

## 9. AI Integration

AI will be integrated as a supporting analytical capability.

Planned features include:

### 9.1 AI-Assisted HEIMS Assistant

Users can ask questions about authorised system data using natural language.

Example questions:
- Which equipment has the highest recorded downtime?
- Which devices have repeated breakdowns?
- What preventive maintenance activities are overdue?
- Which equipment categories have the most maintenance requests?

The assistant must retrieve and analyse actual authorised system data. It must not invent statistics or fabricate equipment records.

### 9.2 Maintenance Pattern Analysis

The system will identify patterns such as:

- Repeated equipment breakdowns.
- Frequently reported faults.
- High-downtime equipment.
- Maintenance workload trends.
- Preventive maintenance completion trends.

### 9.3 Experimental Predictive Maintenance

An experimental machine-learning component will explore whether historical synthetic maintenance data can help estimate equipment maintenance risk.

Potential input variables include:

- Equipment age.
- Historical breakdown frequency.
- Previous repair intervals.
- Recorded downtime.
- Equipment category.
- Preventive maintenance frequency.
- Historical maintenance records.

Potential algorithms include Logistic Regression, Random Forest, and Gradient Boosting.

Models will be evaluated using appropriate validation methods and documented performance metrics.

Predictions must be labelled experimental. Synthetic data cannot establish real-world predictive performance.

## 10. Technical Architecture

The planned technology stack is:

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Recharts

### Backend
- Python
- FastAPI
- Pydantic
- SQLAlchemy
- Alembic

### Database
- PostgreSQL

### Data Analytics and Machine Learning
- Pandas
- NumPy
- Scikit-learn

### Testing
- Pytest
- Vitest
- React Testing Library
- Playwright

### Development and Deployment
- Git
- GitHub
- Docker
- Docker Compose
- Cloud deployment platform

The application will initially use a modular monolithic architecture with separate frontend and backend applications.

## 11. Security and Access Control

The system should implement:

- Secure authentication.
- Role-based access control.
- Server-side permission checks.
- Password hashing.
- Input validation.
- Secure secret management.
- Audit logging.
- Appropriate database access controls.
- Safe document upload handling.
- Error handling and logging.

## 12. Safety and Ethical Boundaries

HEIMS is an educational and research-oriented software project.

The following restrictions apply:

1. Use synthetic equipment and maintenance data.
2. Do not use patient-identifiable or confidential hospital data.
3. Do not connect the application to live medical equipment.
4. Do not control, configure, or modify medical devices.
5. Do not present simulated maintenance records as real service records.
6. Do not claim that the software certifies equipment safety.
7. Do not automatically authorise equipment return to clinical service.
8. Do not replace manufacturer instructions or hospital maintenance procedures.
9. Do not present experimental AI predictions as verified clinical or engineering decisions.
10. Actual inspection, testing, servicing, and repair must remain with appropriately trained and authorised personnel.

## 13. Expected Deliverables

The completed project should include:

- Full-stack web application.
- Relational PostgreSQL database.
- Synthetic hospital equipment dataset.
- Equipment inventory and maintenance workflows.
- Dashboard and reliability analytics.
- AI-assisted operational analysis.
- Experimental predictive maintenance module.
- Authentication and role-based access control.
- Automated testing.
- Technical documentation.
- User guide.
- System architecture and database documentation.
- Docker-based local execution.
- Cloud-hosted demonstration.
- GitHub source repository.

## 14. Project Development Phases

### Release 0 — Foundation
Project structure, requirements, architecture, database design, and initial UI planning.

### Release 1 — Core Clinical Engineering
Authentication, roles, equipment inventory, preventive maintenance, breakdowns, and work orders.

### Release 2 — Analytics
Dashboard, downtime analysis, MTTR, MTBF, equipment availability, and maintenance performance.

### Release 3 — Advanced Equipment Management
Inspections, calibration tracking, spare parts, lifecycle management, notifications, and audit logs.

### Release 4 — AI Integration
AI assistant, maintenance pattern analysis, experimental predictive maintenance, and explainable insights.

### Release 5 — Testing and Portfolio Completion
Security review, automated testing, documentation, Docker setup, deployment, and final project evaluation.

## 15. Project Success Criteria

HEIMS will be considered complete when:

- All twelve modules are implemented to the agreed scope.
- Equipment and maintenance records are correctly linked.
- Core workflows operate reliably.
- Reliability calculations are independently tested.
- Dashboard values match the underlying database.
- Role permissions are enforced.
- AI responses are grounded in authorised data.
- Predictive models are evaluated and appropriately qualified.
- The interface is responsive and accessible.
- Security and audit requirements are addressed.
- Documentation and automated tests are available.
- The application can be demonstrated locally and online.

## 16. Project Philosophy

HEIMS is being developed to demonstrate the practical intersection of:

- Biomedical Engineering.
- Clinical Engineering.
- Hospital Equipment Management.
- Software Engineering.
- Data Analytics.
- Artificial Intelligence.

The priority is to build a technically sound, explainable, safe, and professionally documented system that demonstrates meaningful understanding of Clinical Engineering workflows.
