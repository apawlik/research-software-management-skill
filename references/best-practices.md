# Practical options for researchers

Offer only options addressing a specific need, with trade-offs.
Prefer existing infrastructure and open tools. Examples are not mandatory.

| Need | Practical options and cautions |
|---|---|
| Version control | Git with an institutional repository such as GitLab or another appropriate host (such as GitHub); identify the exact commit or tag; ensure access controls and backups appropriate to the risk. |
| Documentation | README with purpose, installation instructions, examples, instructions on how to reproduce key results, limitations, citation and contact information; separate detailed documentation when necessary. |
| Environment | Requirements files or lockfiles, renv, Julia Project/Manifest files, or containers as appropriate; specify runtime, system dependencies, architecture and external services. Pin versions for reproducible runs; balance maintenance and security. If a Conda environment is used, highlight potential licensing and terms-of-service restrictions associated with Anaconda's package repositories and services. |
| Validation | Scientific reference cases, expected outputs or numerical tolerances; unit, integration or workflow tests as appropriate; CI when feasible. Record evidence of actual execution, not just configuration. |
| Rights and licensing | Confirm ownership, permission and third-party terms before licensing. Open-source licence choices depend on project goals and compatibility. Use SPDX identifiers (https://spdx.org/licenses/) and REUSE (https://reuse.software/) where useful; consult institutional experts in cases of legal uncertainty. Code, data and documentation may need distinct licences. |
| Citation | CITATION.cff (https://citation-file-format.github.io/) or equivalent metadata; version-specific citation with contributors and a persistent identifier where available. Cite software dependencies appropriately. |
| Persistent identifiers (PIDs) and DOIs | Establish whether the software already has a PID and whether obtaining one is appropriate. Explain how to obtain a DOI by depositing a software release in Zenodo (https://zenodo.org/) or a suitable institutional repository. Explain the distinction between version-specific and concept DOIs where supported. Consider Software Heritage identifiers (SWHIDs) for precise identification of archived source code. Identify who will manage identifiers and associated metadata for subsequent releases. |
| Release and archive | Tag versions and deposit releases or source code in a suitable archive (e.g. Zenodo https://zenodo.org/ or Software Heritage https://www.softwareheritage.org/ for source code). Verify what each archive preserves and any access constraints. Do not equate Git hosting with preservation or assume a DOI exists. |
| Sustainability | Name an owner, define the expected maintenance period and support scope, budget for upkeep, and document succession and end-of-life plans. Archiving without ongoing support may be appropriate. |
| Security and privacy | Ensure that there are no secrets in repositories, use access controls and approved storage, and plan updates, recovery and vulnerability and incident reporting where relevant. Do not request private keys, passwords or sensitive data. |

## Optional advanced discussion (after the core plan)

- CodeMeta (https://codemeta.github.io/): richer machine-readable
  metadata and metadata exchange where downstream systems benefit.
- SPDX SBOM (https://spdx.dev/): inventory components and
  licensing and security information where dependency or supply
  chain risks justify it. An SBOM is not a reproducible environment
  or proof of licence compatibility.
- RO-Crate (https://www.researchobject.org/ro-crate/): describe
  and package related research objects and their relationships
  for exchange, preservation or reproducible workflow contexts.
  Consider only where multiple related outputs or interoperability
  requirements make it useful. Do not imply that it is required
  for an SMP, a replacement for environment specification, or
  a mechanism to redistribute restricted data.

Resources are starting points; verify current instructions and
suitability when used. Cite specific sources when advising about
their requirements.