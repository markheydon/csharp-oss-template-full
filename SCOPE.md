# Scope

**Project:** csharp-oss-template-full
**Last updated:** 2025-12-14

Fork owners replace this file with product scope after renaming placeholders ([TEMPLATE.md](TEMPLATE.md)).

---

## In Scope - template maintenance

- Governance and agent assets: `AGENTS.md`, `.agents/skills/`, `.cursor/rules/`, `.cursor/commands/`, `.cursor/settings.json`.
- CI, Dependabot, issue/PR templates, and long-lived scripts under `scripts/` (see [scripts/README.md](scripts/README.md)).
- Dev Container definition for .NET 10 with optional Aspire and Spec Kit features (full template).
- Optional stack **removal** scaffolding (`scripts/remove-*.sh`, `scripts/lib/`, [verify-stack-scripts.yml](.github/workflows/verify-stack-scripts.yml)) for downstream forks.
- Sample placeholder projects (`src/Acme.Project/`, `tests/Acme.Project.Tests/`, `Repo.slnx`) demonstrating build, test, and naming conventions.
- Maintainer runbooks under `plan/` (release, PR policy, basic-template sync, upstream manifest).
- Documentation that explains fork setup, contributing, and template sync (root markdown and optional [docs/](docs/README.md)).

---

## Out of Scope

Do not implement without an explicit scope change.

- Product features in the sample projects beyond placeholders used to prove the template builds.
- A default AppHost or Spec Kit `specs/` tree in the template (forks add these via Aspire / `specify init` when needed).
- NuGet package publishing configuration (optional; see [VERSIONING.md](VERSIONING.md) and [plan/RELEASE.md](plan/RELEASE.md)).
- Ongoing maintenance of downstream product repositories (document sync paths only).
- Documenting remove scripts in `GOALS.md`, `SCOPE.md`, or ADRs (fork hygiene only; see [AGENTS.md](AGENTS.md)).

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| (date) | Initial draft from csharp-oss-template | New repository |
| 2025-12-14 | Scope for full-template maintenance vs fork product work | Documentation alignment |