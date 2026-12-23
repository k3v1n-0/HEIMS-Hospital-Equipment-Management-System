# HEIMS — AI Collaboration Protocol

## 1. Purpose

This document defines the collaboration framework for developing the Hospital Equipment Intelligence & Management System (HEIMS) using ChatGPT, Claude, Gemini and Antigravity.

The purpose is to establish clear responsibilities, reduce duplicated work, maintain technical consistency and ensure that all contributions are reviewed before integration.

## 2. Project Source of Truth

GitHub is the single source of truth for the HEIMS project.

All approved project documentation, source code, configurations, tests and implementation decisions must be reflected in the repository.

AI-generated suggestions and code are not considered approved project changes until they have been reviewed and committed.

## 3. AI Tool Responsibilities

### 3.1 ChatGPT — Project Architect and Technical Lead

Primary responsibilities:

- Define technical requirements and implementation plans.
- Maintain consistency with the approved system architecture.
- Design database models, API contracts and integration workflows.
- Break down development into manageable tasks.
- Help troubleshoot implementation and integration problems.
- Evaluate suggestions from other AI tools.
- Maintain project documentation and development progress.

ChatGPT acts as the central coordination point for the project.

### 3.2 Claude — Independent Reviewer

Primary responsibilities:

- Review generated source code.
- Identify bugs, edge cases and architectural weaknesses.
- Review authentication, authorisation and security practices.
- Evaluate code quality and maintainability.
- Review test coverage and suggest additional test cases.
- Identify inconsistencies between implementation and requirements.

Claude should primarily review existing work rather than independently rewrite large sections of the project.

### 3.3 Gemini — Clinical Engineering and Research Consultant

Primary responsibilities:

- Validate Clinical Engineering workflows.
- Review medical equipment management terminology.
- Research preventive and corrective maintenance concepts.
- Suggest realistic synthetic equipment scenarios.
- Review maintenance, downtime and reliability calculations.
- Help identify clinically or operationally misleading assumptions.
- Provide independent feedback on AI and predictive maintenance methodology.

Gemini must not introduce unsupported clinical claims or assume that simulated data represents validated hospital performance.

### 3.4 Antigravity — Primary Implementation Environment

Primary responsibilities:

- Create and modify project files.
- Implement frontend components and backend services.
- Develop database models and API endpoints.
- Integrate frontend and backend functionality.
- Run the application and resolve implementation errors.
- Execute automated tests.
- Assist with Docker and deployment configuration.

Antigravity is the primary environment for actual software implementation.

## 4. Standard Development Workflow

Every major feature should follow this process:

1. **Planning:** Define the feature, requirements, dependencies and acceptance criteria.
2. **Clinical validation:** Check the relevant Clinical Engineering workflow and terminology.
3. **Technical design:** Establish database, API, frontend and backend changes.
4. **Implementation:** Build the feature in Antigravity.
5. **Testing:** Run relevant unit, integration and frontend tests.
6. **Independent review:** Ask Claude to review the implementation.
7. **Integration review:** Evaluate findings and resolve issues.
8. **Approval:** Review the final changes before committing.
9. **Documentation:** Update relevant project documentation.
10. **Progress tracking:** Record completion and identify the next task.

Not every small change requires all four AI tools. Use the tools according to the complexity and risk of the task.

## 5. File Ownership and Change Control

To avoid conflicting modifications:

- Antigravity is the primary implementation environment.
- Only one AI tool should make the primary edits to a given feature at a time.
- Claude and Gemini should normally provide review findings and recommendations.
- ChatGPT coordinates changes and resolves conflicting suggestions.
- Review file differences before accepting generated changes.
- Do not overwrite working files without checking their existing contents.
- Avoid simultaneous edits to the same files.
- Commit only reviewed and tested changes.

## 6. Technical Consistency

All AI tools must follow the approved HEIMS architecture.

The agreed technology stack is:

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Recharts

**Backend**
- Python
- FastAPI
- Pydantic
- SQLAlchemy
- Alembic

**Database**
- PostgreSQL

**Analytics and Machine Learning**
- Pandas
- NumPy
- Scikit-learn

**Testing**
- Pytest
- Vitest
- React Testing Library
- Playwright

**Infrastructure**
- Git and GitHub
- Docker
- Docker Compose

Any proposed architectural change must be reviewed before implementation.

## 7. Security and Safety Requirements

All AI tools must respect these project boundaries:

- Use synthetic data and publicly available technical references.
- Never introduce real patient information or private hospital records.
- Never expose passwords, API keys, tokens or other secrets.
- Store credentials in environment variables.
- Enforce role-based access control on the backend.
- Do not allow the AI assistant to execute unrestricted database queries.
- Do not allow AI to autonomously modify equipment records.
- Do not automate maintenance, repair or return-to-service decisions.
- Do not claim that HEIMS is a certified medical-device safety system.
- Do not replace manufacturer instructions or authorised Clinical Engineering personnel.

HEIMS is an educational and portfolio project, not a validated clinical deployment.

## 8. Review and Approval Rules

A feature is ready for approval when:

- It satisfies its defined requirements.
- It follows the approved architecture.
- Relevant automated tests pass.
- No known critical security issues remain.
- Its Clinical Engineering logic has been reviewed where applicable.
- Documentation has been updated.
- The changes have been inspected before committing.

Unresolved high-risk issues must be addressed before the feature is marked complete.

## 9. Communication Protocol

Each AI task should include:

- Project name and context.
- Exact feature or problem.
- Relevant existing files.
- Expected output.
- Technical constraints.
- Safety and security requirements.
- Whether the AI should implement, review or research.

AI tools should report assumptions, limitations, uncertainties and proposed changes explicitly.

## 10. Version Control

GitHub is the authoritative project repository.

Recommended practices:

- Use descriptive commit messages.
- Keep commits focused on related changes.
- Avoid committing environment files containing secrets.
- Review changes before merging or committing.
- Maintain a working application state whenever practical.
- Record significant architectural decisions.

## 11. Definition of Completion

A feature is considered complete only after implementation, testing, review, approval and documentation.

An AI-generated code snippet or successful visual demonstration alone does not establish completion.

## 12. Guiding Principle

**One project. One architecture. One source of truth. Four complementary AI tools.**

The objective is to combine technical implementation, independent review, Clinical Engineering knowledge and central project coordination to produce a reliable, well-documented and technically defensible HEIMS portfolio project.
