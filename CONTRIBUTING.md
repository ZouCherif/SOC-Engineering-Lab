# Documentation and change workflow

[Home](README.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

The documentation serves two audiences: a reader discovering the project and an engineer reproducing or auditing the configuration. The main chapters should be understandable without opening the reference pages.

## Structure

| Location | Purpose |
|---|---|
| README.md | Project purpose, architecture, key results and chronological navigation |
| docs/NN-topic.md | Main walkthrough: objective, implementation, decisions, validation, result |
| docs/reference/ | Detailed settings, command recipes, test evidence and dated limitations |
| assets/diagrams/ | Editable diagram sources and matching rendered exports |
| assets/screenshots/ | Original evidence and indexes |
| ROADMAP.md / CHANGELOG.md | Planned work and significant changes |

Do not create empty future chapters or folders. Keep unfinished implementation notes outside the main walkthrough until the work is validated; track the next milestone in the roadmap. Add reusable scripts or sanitized configuration files only when there is a concrete implementation to maintain. Keep long commands and identifiers in references or collapsed sections.

## Diagram scope

Keep the README topology a general infrastructure overview (zones, systems, roles and deployment status). Put detailed telemetry flows, port-level dependencies and component-specific diagrams in the relevant chapter or reference. Preserve dated baseline diagrams used as historical evidence.

## Writing style

Write clear English in the first person when describing completed work. Explain an unfamiliar acronym at first use, then use the technical term consistently. Prefer short paragraphs, descriptive headings, a table for settings and a diagram for relationships. Place validation and the most informative evidence near the configuration it demonstrates.

For commands, identify the machine, privileges, prerequisites and whether the recipe is for a fresh build. Never imply that commands were executed if they are illustrative or reconstructed. Use **Deployed**, **Planned**, **Target**, **Pending verification**, and **Validated** consistently. Keep stable test IDs and historical test scope. Do not equate an expected block with a failed test or a recorded event with a detected attack.

Retain significant troubleshooting when it explains a meaningful decision, diagnostic method or result. Routine installation clicks, typos and resource-tuning attempts are not part of the project narrative. Prioritize a small number of screenshots that show meaningful configuration or test results; use original terminal or JSON exports for precise proof rather than duplicating every result as an image.

## Review checklist

- [ ] The chapter tells a coherent story without requiring the reference.
- [ ] Settings and claims agree with the architecture, reference and roadmap.
- [ ] Positive and negative tests distinguish expected behavior, observed result and evidence.
- [ ] Commands are contextualized; long procedures are optional.
- [ ] Relative links, section anchors, images and Markdown formatting are checked.
- [ ] No planned capability is described as deployed or validated.
- [ ] No credentials, raw backups or private data are committed.
- [ ] Recovery limitations and material unresolved issues remain visible.
- [ ] README metrics and changelog reflect only supported outcomes.

Keep screenshots focused on configuration and validation results. Preserve original screenshots or record necessary redactions; screenshot checksum inventories are not needed. Review the entire Git history before any public release. A .gitignore does not remove tracked secrets.

## Editorial references

- [Google Developer Documentation Style Guide](https://developers.google.com/style/) — clear, direct, audience-aware language and procedures.
- [Diátaxis](https://diataxis.fr/start-here/) — separate explanations and technical references according to reader needs.
- [GitHub: Organizing information with collapsed sections](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections).
- [Write the Docs: Docs as Code](https://www.writethedocs.org/guide/docs-as-code/).
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — security testing guidance, not a claim of compliance.
