# CanBeWell 2.0 — Healthcare Web Application Quality Assurance

Graduate research project | University of Ottawa | Summer 2021

## Executive summary
CanBeWell provides preventive healthcare information to Canadian patients and providers. Frequent changes to its React-based web application made repeated manual testing labour-intensive. Building on a 2020 co-op with the research team, I proposed automated functional testing and developed a Cypress/JavaScript test suite, alongside manual content, link and regression validation.

## Business problem
Repeated manual testing consumed development resources and complicated release readiness. The objective was to establish a repeatable testing approach that could detect functional and information-quality defects earlier.

## Project workflow
```mermaid
flowchart TD
 A[Stakeholder requirements] --> B[Excel test plan]
 B --> C[Manual baseline testing]
 B --> D[Cypress JavaScript automation]
 E[Approved content spreadsheets] --> F[Content and URL validation]
 G[React web application] --> C
 G --> D
 G --> F
 C --> H[Compare expected and actual results]
 D --> H
 F --> H
 H --> I[GitHub defect tracking]
 I --> J[Developer fixes]
 J --> K[Regression verification]
 K --> L[Research report and recommendations]
```

## Deliverables
- Functional, content and URL test plans.
- Manual cross-device and browser validation.
- Cypress environment and JavaScript functional test scripts.
- Defect tracking and regression verification.
- Comparative evaluation of Cypress and Selenium.
- 46-page graduate research report.

## Technology
JavaScript, Cypress, React (application under test), Node.js, Excel, GitHub, Trello, Slack and VS Code.

## Documentation
- [Business problem and objectives](documentation/business-problem.md)
- [Methodology and testing strategy](documentation/testing-strategy.md)
- [Data validation and information quality](documentation/data-validation.md)
- [Tool evaluation](documentation/tool-comparison.md)
- [Findings, limitations and recommendations](documentation/findings-and-recommendations.md)
- [Historical automation source](Research%20project_JuveriyaZameer/Can_be_well.js)

## Results and limitations
The project delivered a repeatable functional automation approach and documented defects and verification procedures. The historical source contains 64 test declarations (including potentially repeated scenarios); this is not a verified pass count. No independently validated time or cost savings are claimed. The 2021 scripts have not been rerun against the current application. Historical dependencies and selectors may require updates.

## Research context
Graduate project DTI 6997, supervised by Professor Liam Peyton. This portfolio describes my QA contributions, not ownership of the entire CanBeWell application. No patient records are required for the documented testing approach. Original research artifacts should be reviewed for permission and personal information before redistribution.
