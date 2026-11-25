# Documentation and Change Workflow

[Project overview](README.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

Treat documentation as part of the engineering deliverable. Write in clear technical English for readers familiar with networking and Linux/Windows administration. Retain lab-specific information, decisions and evidence; link to vendor guides for generic installation steps.

## Where information belongs

| Location | Responsibility |
|---|---|
| `README.md` | Purpose, demonstrated results, architecture overview, reproduction entry point |
| `ROADMAP.md` | Planned work and completion criteria |
| `architecture/network-topology.md` | Trust boundaries and architecture decision register |
| `architecture/ip-addressing.md` | Authoritative address and endpoint inventory |
| `architecture/firewall-policy.md` | Ordered rules, aliases, flow matrix and limitations |
| `infrastructure/<component>/` | Lab-specific installation and configuration procedures |
| `validation/` | Dated test scope, commands, expected and observed results, evidence and limitations |
| `assets/diagrams/` | Editable diagram sources and matching exports |
| `assets/screenshots/` | Indexed, reviewed evidence |
| `CHANGELOG.md` | Meaningful implementation and documentation changes |

Avoid duplicate inventories. Short summaries may link to the authoritative document. Do not create empty sections or directories for future functionality.

## Writing conventions

Use descriptive sentence-case headings, fenced code blocks with the correct language, tables for structured settings, relative links for repository content, and official vendor sources for version-specific behavior. State the machine and required privilege before commands; separate runnable commands from illustrative output. For a procedure, state prerequisites, required configuration, verification and recovery considerations when relevant.

Use **Deployed**, **Planned**, **Rebuild target**, **Pending verification** and **Validated** consistently. Validated refers to a specific tested behavior, not general security. Keep historical test reports dated and preserve stable test and evidence IDs. A client timeout alone is not proof of firewall enforcement.

Record significant architecture decisions with an ID, context, decision and consequences. Use the lightweight register until a decision requires a separate ADR. Record troubleshooting only when it reveals a meaningful dependency, configuration issue, diagnostic method or security trade-off. Routine typos, transient installation clicks and generic learning notes do not belong in the project narrative.

## Definition of done

Before committing an implementation change:

- [ ] Update the canonical configuration, architecture and diagram source/export where applicable.
- [ ] Explain meaningful decisions and risks; label unverified values and planned capabilities.
- [ ] Run relevant positive and negative tests; record date, scope, expected/observed results and evidence.
- [ ] Review relative links, rendered Markdown, command context and consistency of terminology.
- [ ] Review new files and staged changes for secrets, personal data and unnecessary raw artifacts.
- [ ] Update README metrics and roadmap only when supported; add a short changelog entry for meaningful changes.
- [ ] Preserve a recovery point when needed and use a clear Git commit message (e.g. `docs:`, `feat:`, `test:`, `fix:`).

Record raw evidence only when useful; link or embed the most informative screenshots and keep an evidence index. If a capture is redacted, record that fact and calculate the checksum of the published derivative. Do not alter original evidence silently. Store credentials, raw pfSense XML, VM files and private material outside the repository. A .gitignore is not a secret scanner and does not remove tracked files or history. Review the full history before any public release.

## References

- [Google documentation best practices](https://google.github.io/styleguide/docguide/best_practices.html)
- [Google developer documentation style guide](https://developers.google.com/style)
- [Diátaxis documentation framework](https://diataxis.fr/start-here/)
- [Write the Docs — Docs as Code](https://www.writethedocs.org/guide/docs-as-code/)
- [GitHub — About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Michael Nygard — Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [C4 model — Diagram notation](https://c4model.com/diagrams/notation)
- [NIST SP 800-115 — Security testing and assessment](https://csrc.nist.gov/pubs/sp/800/115/final) (guidance, not a claim of compliance)
- [Keep a Changelog](https://keepachangelog.com/)
- [GitHub — Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
