# Data validation and information quality

## Inputs
Stakeholder-approved Excel content sheets, web application output and external reference URLs.

## Validation flow
```mermaid
flowchart LR
 A[Approved Excel content] --> C[Expected content]
 B[Application output] --> D[Actual content]
 C --> E[Compare]
 D --> E
 E --> F{Match?}
 F -->|Yes| G[Record pass]
 F -->|No| H[Document discrepancy]
 H --> I[Defect review and correction]
 I --> J[Revalidate]
```

## Checks
- Compare displayed text with approved spreadsheet rows for relevant user scenarios.
- Verify navigation and external reference links.
- Check missing content, inconsistent labels and language presentation.
- Record expected and actual outcomes and escalate discrepancies.

This is source-to-application reconciliation, not clinical validation or patient-record analysis.
