# Methodology and testing strategy

1. Review stakeholder requirements and prepare Excel test plans with steps, expected outcomes and pass/fail fields.
2. Establish a manual baseline for functionality, content and links.
3. Select Cypress for JavaScript-based functional automation; configure the test environment.
4. Implement tests for forms, input boundaries, navigation and UI components.
5. Compare expected and actual behaviour; report validated defects in GitHub.
6. Recheck fixes and perform regression testing after changes.
7. Communicate progress through team meetings, Slack and Trello; document findings.

## Coverage
Manual testing included Windows, macOS, iPhone and Android, with Chrome and Safari. Automated coverage focused on functional behaviour; manual cross-platform coverage should not be confused with automated coverage.

## Reproduction
The archived JavaScript script uses historical Cypress conventions and application selectors. A compatible Cypress/Node environment and authorized test instance are prerequisites. No current dependency lockfile or verified execution environment is supplied; do not assume the script runs unchanged.
