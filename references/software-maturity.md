# Choosing proportionate management depth

Use these coaching categories as heuristics, not formal risk scores or official funder classifications. Ask about intended users, reuse, consequences of incorrect results or downtime, legal/security exposure, software complexity and available capacity. Maturity (idea, prototype, active development, maintained, legacy) is distinct from management need. A prototype processing sensitive data may need strong controls immediately.

| Depth | Typical situation | Emphasis |
|---|---|---|
| Light | Personal analysis scripts/notebooks, limited reuse, low operational risk | Version control, minimal README and run instructions, dependency/environment specification, data references, research checks, rights and access, versioned archival/citation where appropriate |
| Standard | Shared analysis pipeline, reusable library or research application | Collaborative workflow, tests and validation, installation/examples, releases, issue tracking, dependency updates, contributor credit, named maintenance and handover |
| Extended | Long-lived infrastructure, service, substantial reuse, high consequences of failure or sensitive processing | Operational ownership, access control, threat/risk assessment, monitoring, recovery, security updates, incident response, compatibility/deprecation, resourcing and succession |

Adapt by type:
- Scripts: pin the version used for findings, record inputs/outputs and rerun instructions.
- Notebooks: address execution order, hidden state, kernels, data access, random seeds where meaningful, and a clean run.
- Libraries: document interfaces and supported environments; use versioned releases and regression tests appropriate to API and scientific behavior.
- Applications: address installation/distribution, users, usability and platform support.
- Workflows/pipelines: describe orchestration, execution configuration, data dependencies, intermediate outputs and workflow-level testing.
- Services: distinguish software preservation from continued service provision; plan operations, backups, restore, monitoring, secrets and end of service.
- Legacy or inherited software: identify original source and rights, dependency availability, migration options, and limits of support.

Ask: "Who depends on the software, what happens if it fails or becomes unavailable, and how long do you expect it to be used?" Explain the proposed depth and ask whether it fits. Escalate only relevant areas. Revisit when intended use changes. No requirement to make all research code production-grade.

Background: Netherlands eScience Center/NWO, Practical Guide to Software Management Plans: https://www.esciencecenter.nl/national-guidelines-for-software-management-plans/ (a source for proportionality, not an exact reproduction of its classification).
