
# HEIMS — AI and Machine Learning Methodology

## 1. Introduction

This document defines the artificial intelligence and machine-learning methodology for HEIMS (Hospital Equipment Intelligence & Management System).

AI is intended to support Clinical Engineering workflows by making equipment-management information easier to analyse, understand, and interpret.

The AI implementation will consist of two primary capabilities:

1. AI-assisted operational insights using actual HEIMS application data.
2. Experimental predictive maintenance using historical synthetic maintenance data.

These capabilities will be developed, tested, and evaluated separately.

## 2. AI Development Objectives

The objectives are to:

- Make equipment-management information accessible through natural-language questions.
- Identify maintenance and breakdown patterns.
- Analyse equipment downtime and reliability.
- Support interpretation of maintenance trends.
- Explore machine-learning methods for maintenance risk estimation.
- Provide explainable and traceable AI outputs.
- Demonstrate the responsible integration of AI into Clinical Engineering software.

AI must remain a decision-support capability, not an autonomous equipment-management authority.

## 3. AI Architecture

The AI components will be integrated into the FastAPI backend.

The planned structure is:

```text
backend/app/ai/
|
├── assistant.py
├── data_retrieval.py
├── query_classifier.py
├── insights.py
├── predictive_maintenance.py
├── explainability.py
├── prompts.py
└── providers/
    ├── base.py
    └── configured_provider.py
```

Responsibilities:

- assistant.py: Coordinates AI assistant requests.
- data_retrieval.py: Retrieves authorised application data.
- query_classifier.py: Identifies the type of user question.
- insights.py: Produces deterministic operational insights.
- predictive_maintenance.py: Handles model training and inference.
- explainability.py: Produces explanations of analytical and model outputs.
- prompts.py: Maintains version-controlled prompt templates.
- providers/: Contains the language-model provider integration.

The application must be able to operate its core equipment-management functions even when an external AI provider is unavailable.

## 4. AI Capability 1 — HEIMS Natural-Language Assistant

### 4.1 Purpose

The HEIMS assistant will allow authorised users to ask questions about equipment and maintenance information using natural language.

It will translate questions into approved data-retrieval and analytical operations.

### 4.2 Example Questions

Equipment management:

- How many infusion pumps are registered?
- Which department has the most equipment?
- Which devices are currently out of service?
- Show equipment with expired warranties.

Maintenance:

- Which preventive maintenance activities are overdue?
- How many work orders are currently open?
- Which equipment has repeated maintenance requests?
- What is the monthly maintenance workload?

Reliability:

- Which equipment has the highest recorded downtime?
- What is the average MTTR for a selected equipment category?
- Which equipment has the lowest calculated availability?
- How has breakdown frequency changed over time?

### 4.3 Processing Workflow

The assistant will follow this workflow:

1. Receive the user's question.
2. Authenticate the user.
3. Verify the user's permissions.
4. Classify the question.
5. Identify the relevant approved data source.
6. Retrieve permitted records.
7. Perform deterministic calculations where required.
8. Construct a structured result.
9. Pass the result to the language model for explanation.
10. Validate the generated response.
11. Return the response with relevant data context.

### 4.4 Data Grounding

The language model must not independently invent equipment counts, maintenance statistics, downtime values, or reliability indicators.

Numerical information must originate from:

- PostgreSQL query results.
- Validated backend services.
- Tested analytics functions.
- Approved model outputs.

The language model may explain the results, but it must not change their values.

### 4.5 Access Control

The assistant must follow the same role-based access rules as the rest of HEIMS.

For example:

- Department Staff may only access permitted equipment and request information.
- Biomedical Engineers may access their authorised engineering workflows.
- Clinical Engineering Managers may access broader operational analytics.
- Administrators may access authorised system-management information.

The assistant must never bypass backend permission checks.

### 4.6 Read-Only Operation

The initial AI assistant will be read-only.

It must not independently:

- Change equipment status.
- Complete maintenance records.
- Close work orders.
- Modify spare-part quantities.
- Schedule maintenance.
- Authorise equipment return to service.
- Delete records.

Future write-capable workflows would require explicit user confirmation, normal backend validation, permission checks, and audit logging.

## 5. AI Capability 2 — Maintenance Pattern Analysis

### 5.1 Purpose

The maintenance pattern analysis component will identify potentially useful trends in equipment-management data.

This component should initially use deterministic statistical methods rather than relying entirely on a language model.

### 5.2 Planned Insights

The system may identify:

- Equipment with repeated breakdown reports.
- Equipment with unusually high recorded downtime.
- Equipment with frequent corrective maintenance.
- Departments with high maintenance workloads.
- Categories with increasing breakdown frequency.
- Preventive maintenance completion trends.
- Equipment with multiple unresolved work orders.
- Repeated fault categories.

### 5.3 Analytical Methods

Potential methods include:

- Frequency analysis.
- Grouped statistical summaries.
- Time-series aggregation.
- Moving averages.
- Trend analysis.
- Outlier detection.
- Category comparisons.

### 5.4 Output Requirements

Each insight should include:

- Insight title.
- Equipment or department concerned.
- Relevant observation period.
- Supporting data.
- Calculation or detection method.
- Explanation.
- Data limitations.

The system must distinguish a statistical pattern from a confirmed equipment fault or engineering diagnosis.

## 6. AI Capability 3 — Experimental Predictive Maintenance

### 6.1 Purpose

The predictive maintenance module will explore whether historical maintenance information can be used to estimate the likelihood of a defined future maintenance event.

This is an experimental research component.

The model must not be represented as a clinically validated or operationally proven prediction system.

### 6.2 Prediction Target

The initial research target will be:

**Estimate whether an equipment item will experience a qualifying recorded breakdown within a defined future observation window.**

The prediction window and event definition must be fixed before dataset creation and model evaluation.

A possible initial experimental window is 30 days.

The label must be constructed from events occurring after the prediction timestamp.

### 6.3 Potential Input Features

Equipment information:

- Equipment category.
- Equipment age.
- Expected service life.
- Equipment criticality.

Maintenance history:

- Previous breakdown count.
- Previous corrective maintenance count.
- Time since last corrective maintenance.
- Historical repair intervals.
- Preventive maintenance frequency.
- Preventive maintenance completion history.

Operational history:

- Recorded downtime during a defined historical window.
- Historical breakdown frequency.
- Number of previous work orders.

Only information available at the prediction timestamp may be used.

Future events must never leak into historical input features.

### 6.4 Dataset Requirements

The initial dataset will be synthetic.

It should contain:

- Multiple equipment categories.
- Different equipment ages.
- Different maintenance histories.
- Different breakdown frequencies.
- Completed and incomplete maintenance histories.
- Equipment with and without recorded failures.
- Sufficient examples of the target event and non-event classes.

The synthetic data-generation process must be documented.

The model must not be trained and evaluated using artificially convenient patterns that make its results misleading.

### 6.5 Candidate Algorithms

The following models may be evaluated:

**Baseline Model**
- Dummy Classifier.

**Interpretable Model**
- Logistic Regression.

**Tree-Based Models**
- Random Forest Classifier.
- Gradient Boosting Classifier.

The final model should be selected using evaluation results rather than algorithm popularity.

### 6.6 Training and Evaluation

The methodology must include:

1. Dataset inspection.
2. Data cleaning.
3. Feature engineering.
4. Target construction.
5. Train-validation-test separation.
6. Preprocessing fitted only on training data.
7. Baseline evaluation.
8. Candidate model comparison.
9. Hyperparameter selection using training and validation data.
10. Final evaluation on an untouched test set.
11. Model limitation documentation.

Where records are time-dependent, use chronological splitting or another evaluation strategy that prevents future information from entering the training process.

If multiple records belong to the same equipment item, evaluation must also consider equipment-level grouping where appropriate.

### 6.7 Evaluation Metrics

The model may be evaluated using:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- PR-AUC.
- Confusion matrix.
- Calibration assessment.

Because missed breakdown-risk events may matter more than overall accuracy, recall and precision-recall performance should receive particular attention.

Metrics must be interpreted in the context of class imbalance and the synthetic dataset.

### 6.8 Explainability

The system should provide understandable explanations of model outputs.

Possible approaches:

- Logistic Regression coefficients.
- Feature importance.
- Permutation importance.
- SHAP, if justified and correctly implemented.

Explanations must distinguish model associations from causal relationships.

A feature being important to a model does not prove that it causes equipment failure.

### 6.9 Prediction Output

An experimental prediction may include:

- Equipment asset ID.
- Prediction timestamp.
- Prediction window.
- Estimated risk category.
- Model version.
- Relevant feature explanations.
- Evaluation disclaimer.

Risk categories must be based on documented thresholds.

The application must not imply that a prediction is a confirmed fault or an instruction to repair equipment.

## 7. AI Provider Integration

The system should support a provider-independent integration design.

The AI provider must be configurable without changing core equipment-management services.

Requirements:

- API keys stored only in backend environment variables.
- No secrets committed to GitHub.
- Appropriate request timeouts.
- Error handling for unavailable providers.
- Request and response validation.
- Controlled model access.
- Usage and cost monitoring where supported.
- No unnecessary transmission of application records.

The initial provider and model will be selected during implementation.

## 8. AI Security and Privacy

The AI implementation must:

1. Use synthetic application data.
2. Avoid patient-identifiable information.
3. Enforce backend authorisation before retrieval.
4. Minimise data sent to external providers.
5. Protect API credentials.
6. Validate retrieved records.
7. Prevent language-model output from executing arbitrary database operations.
8. Treat user questions and retrieved content as untrusted input.
9. Avoid exposing information belonging to unauthorised roles.
10. Record relevant AI interactions without unnecessarily storing sensitive information.

## 9. AI Evaluation Strategy

### 9.1 Assistant Evaluation

The assistant should be tested using a predefined set of questions.

Evaluation dimensions:

- Numerical accuracy.
- Data grounding.
- Correct interpretation.
- Permission enforcement.
- Appropriate uncertainty.
- Response relevance.
- Resistance to unsupported assumptions.

Expected results must be compared with independently calculated ground-truth answers.

### 9.2 Maintenance Insight Evaluation

Evaluate whether:

- Detected patterns match source data.
- Time windows are correct.
- Counts are reproducible.
- Missing data is handled correctly.
- Explanations accurately describe the evidence.

### 9.3 Predictive Model Evaluation

Evaluate:

- Performance against the baseline.
- Generalisation to held-out records.
- Performance across equipment categories.
- Class imbalance.
- Calibration where appropriate.
- Feature stability.
- Limitations caused by synthetic data.

## 10. AI Failure Handling

The application must handle:

- AI provider timeouts.
- Provider rate limits.
- Invalid model responses.
- Missing database records.
- Insufficient historical data.
- Unsupported questions.
- Permission-denied requests.
- Model-loading errors.
- Prediction failures.

When AI is unavailable, normal equipment-management functionality must continue to work.

The application should provide a clear message rather than inventing a response.

## 11. Ethical and Operational Limitations

HEIMS AI is an educational and research demonstration.

It must not:

- Diagnose medical conditions.
- Make patient treatment recommendations.
- Control medical equipment.
- Certify equipment safety.
- Automatically authorise equipment return to clinical use.
- Replace authorised Biomedical Engineers.
- Replace manufacturer service instructions.
- Present synthetic-data predictions as real-world validated performance.
- Claim causal relationships from statistical associations alone.

All real-world inspection, servicing, repair, and safety decisions remain with appropriately trained and authorised personnel.

## 12. Future Research Opportunities

Possible future extensions include:

- Survival analysis for time-to-failure research.
- Explainable predictive maintenance.
- Anomaly detection.
- Equipment-category-specific modelling.
- Maintenance optimisation research.
- Natural-language report generation.
- Multimodal analysis of approved technical documentation.
- Comparative evaluation of different AI providers.

These extensions will only be added if they provide meaningful research value and do not compromise the project's scope or safety boundaries.

## 13. Document Status

Document: AI and Machine Learning Methodology  
Project: HEIMS  
Version: 1.0  
Status: Initial methodology baseline  

Dependencies:
- PROJECT_OVERVIEW.md
- REQUIREMENTS.md
- SYSTEM_ARCHITECTURE.md
- DATABASE_DESIGN.md
