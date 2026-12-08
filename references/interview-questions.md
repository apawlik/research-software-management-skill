# Adaptive interview question bank

Ask only relevant unanswered questions. Do not display this bank as a questionnaire unless requested. Start with one question and adapt follow-ups to the answer. Where a user says "I don't know", explain the decision, offer a manageable option, or record it for later. For multiple software components, identify shared practices and component-specific differences.

## Scope
- What software are you developing or maintaining, and what research task does it support?
- Is it new code, an extension, a workflow, a library, an application or a service? What outputs depend on it?
- Who will use it now and later? Is this for a specific funder or institutional template?
- What are the consequences of wrong results, unavailable software or inappropriate access?

## People and resources
- Who develops it and who is responsible for maintaining the software and plan?
- What time, expertise, funding and infrastructure are available? Who takes over when someone leaves?
- Are there external collaborators, institutional ownership constraints or agreements?

## Development and storage
- Where is the code now? Is there version control, a shared repository, access management and a recovery plan?
- How are changes reviewed and tracked? For solo code, how are versions used in research identified?
- What happens if a laptop or hosting account is lost?

## Documentation
- What would someone need to know to install, run, understand or extend it?
- Who is the audience and where will instructions/examples live? How will documentation stay synchronized?
- For a notebook: can it be run from a fresh kernel in the documented order?

## Dependencies and reproducibility
- What languages, runtime, libraries, OS, system tools, external services and hardware are necessary?
- How will versions/configuration and execution instructions be captured? Is there an environment specification or lockfile?
- Which datasets, parameters and seeds are required? Where are they referenced and how can authorized users obtain them?
- What outputs or tolerances will demonstrate that the relevant research workflow was reproduced? What cannot be reproduced and why?

## Quality
- How do you know the software produces scientifically valid results? What reference cases, comparisons or checks exist?
- What testing is feasible? Who runs it, when, and how are failures handled?
- How will issues and regressions be reported and resolved? Does risk justify independent validation or review?

## Rights, licences and access
- Who owns the code and what agreements or funder rules apply? Is the right to redistribute established?
- Are third-party code, models, data or services included? What restrictions or incompatible licences are known?
- Who should be able to access the source and outputs? Are there privacy, ethics, security or commercial reasons for restrictions?
- Is a licence already chosen? If not, explain options and request institutional advice when ownership/compatibility is unclear. Never choose on behalf of the researcher without agreement.

## Releases, metadata and citation
- How will users obtain an identifiable release? Which version is associated with each publication?
- What metadata (title, contributors, version, licence, description, identifiers) and preferred citation will accompany the release?
- Is an appropriate archive or registry available? Are there constraints on publishing code or metadata?

## Preservation and sustainability
- What needs to remain available after the project: source, releases, environment, instructions, service, data references?
- For how long, where, and with whose resources? What are the support and update expectations?
- If active maintenance stops, how will the software be marked, archived or handed over?

## Additional branches
- Service: Who owns deployment and operations? How are backups restored, secrets managed, incidents reported, patches applied, uptime needs handled and shutdown communicated?
- Sensitive research: What data classification, approvals, access controls and disclosure limits apply? Reference the DMP and avoid actual sensitive data/secrets.
- Legacy: Which versions and dependencies still work? What are rights, preservation/migration options and known limitations?
- AI components: What model/service versions, configuration, provenance, licences, evaluation, privacy constraints and non-determinism affect reproducibility? Do not assume disclosure or redistribution rights.

## Final decisions
- What actions are most important before the next research milestone? Who can own each and when can it realistically be done?
- When should the SMP be reviewed? Are any unresolved obligations blocking publication or deployment?
- Only then, if helpful, discuss optional metadata automation, SBOMs or RO-Crate. Ask if the researcher wants to explore them.
