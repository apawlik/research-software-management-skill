# AI skill for Research Software Management Plan Coach

This skill guides you through creating or revising a Software Management Plan (SMP) for your research software. The skill is relevant for those who already are familiar with SMPs and those who are completely new to the concept. 

**Safety note**

If your software is closed source and you do not intend to make it openly
available, you can still use this skill to help you conceptualise and
develop a Software Management Plan. You do not need to provide the AI
assistant with your source code for the skill to work.

The skill explicitly instructs the AI assistant **not** to request
authentication credentials, secrets or other sensitive information that
may be embedded in your software. Instead, it guides you through
considerations related to identifying, protecting and managing such
information without requiring you to disclose it.

Always follow your organisation's policies regarding the use of AI
assistants and the sharing of confidential or sensitive information.

# Installation and use

1. Go to the [latest release](https://github.com/apawlik/research-software-management-skill/releases/latest).
2. Download `skill.zip` from the release assets.

**Important**: Do not extract the ZIP file before uploading it to your AI assistant. Use the `skill.zip` release asset rather than the automatically generated source code archive.

4. Upload the ZIP file to your AI assistant's skill management interface. 
5. Enable the skill if required.

 
### ChatGPT

1. Open **Plugins → Skills**.
2. Select **Add → Upload from your computer**.
3. Upload `skill.zip`.
4. Type `@` and select the skill which should be listed in the installed/available skills.

### Claude

1. Open **Customize → Skills**.
2. Select **+ → Create skill → Upload a skill**.
3. Upload `skill.zip` and enable the skill.
4. Type `/` and select the skill which should be listed in the installed/available skills.

Start a new conversation and ask your AI assistant to help you develop a Software Management Plan (SMP).
> Help me develop a Software Management Plan for my research software project.

More info:
[Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
[Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

The skill can also be used with other AI assistants supporting the [Agent Skills specification](https://agentskills.io/). Follow the platform-specific instructions for installing custom skills.

# References

## Software Management Plans

- Alves, R., Bampalikis, D., Castro, L. J., Fernández, J. M., Harrow, J., Kuzak, M., Martin, E., Psomopoulos, F. E., & Via, A. (2021). *ELIXIR Software Management Plan for Life Sciences*. https://doi.org/10.37044/osf.io/k8znb
- Grossmann, Y. V., Lanza, G., Biernacka, K., Hasler, T., & Helbig, K. (2024). Software management plans – Current concepts, tools, and application. *Data Science Journal, 23*, Article 43. https://doi.org/10.5334/dsj-2024-043
- Martinez-Ortiz, C., Martinez Lavanchy, P., Sesink, L., Olivier, B. G., Meakin, J., de Jong, M., & Cruz, M. (2022). *Practical guide to Software Management Plans* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.7248877
- The Software Sustainability Institute. (2018). *Checklist for a Software Management Plan* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.2159713
- The Turing Way – [Software Management Plans](https://book.the-turing-way.org/reproducible-research/rdm/rdm-smp/)

## FAIR Research Software

- Barker, M., Chue Hong, N. P., Katz, D. S., Lamprecht, A.-L., Martinez-Ortiz, C., Psomopoulos, F., Harrow, J., Castro, L. J., Gruenpeter, M., Martinez, P. A., & Honeyman, T. (2022). Introducing the FAIR Principles for research software. *Scientific Data, 9*, Article 622. https://doi.org/10.1038/s41597-022-01710-x
- Chue Hong, N. P., Katz, D. S., Barker, M., Lamprecht, A.-L., Martinez, C., Psomopoulos, F. E., Harrow, J., Castro, L. J., Gruenpeter, M., Martinez, P. A., Honeyman, T., Struck, A., Lee, A., Loewe, A., van Werkhoven, B., Jones, C., Garijo, D., Plomp, E., Genova, F., … RDA FAIR4RS WG. (2022). *FAIR Principles for Research Software (FAIR4RS Principles)* (Version 1.0). Zenodo. https://doi.org/10.15497/RDA00068
- [Five Recommendations for FAIR Software](https://fair-software.eu/)

## Research Software Sustainability and Reproducibility

- [The Turing Way](https://book.the-turing-way.org/)
- [Research Software Alliance (ReSA)](https://www.researchsoft.org/)

## Licensing and Copyright

- [Choosing an Open Source Licence – Software Sustainability Institute](https://www.software.ac.uk/guide/choosing-open-source-license)
- [SPDX Licence List](https://spdx.org/licenses/)
- [REUSE](https://reuse.software/)

## Software Citation and Preservation

- [Citation File Format (CFF)](https://citation-file-format.github.io/)
- [Software Heritage](https://www.softwareheritage.org/)

## Software Metadata and Interoperability

- [CodeMeta](https://codemeta.github.io/)
- [RO-Crate](https://www.researchobject.org/ro-crate/)

## AI use disclosure

This skill was created with assistance from ChatGPT using `/create-skill`.
