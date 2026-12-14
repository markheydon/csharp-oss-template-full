# Goals

**Project:** csharp-oss-template-full
**Owner:** Template maintainer (fork owners replace this file)
**Last updated:** 2025-12-14

---

## Why This Exists

Provide the **full** GitHub template for Mark Heydon-style open source .NET repositories: governance markdown, agent skills and Cursor rules, CI, optional GitHub Releases on tags, Dev Containers / Codespaces, optional **Aspire** and **Spec Kit** stacks, and xUnit v3 sample projects. Downstream forks rename placeholders and delete stack scaffolding they do not need.

The [basic template](https://github.com/markheydon/csharp-oss-template) is generated from this repository; see [plan/TEMPLATE_SYNC.md](plan/TEMPLATE_SYNC.md).

---

## Goals for ongoing maintenance

- **G1:** Keep shared governance (skills, rules, CI, Dependabot patterns, verification scripts) accurate and merge-ready on `main`.
- **G2:** Document and verify optional stack removal (`scripts/remove-*.sh`) for forks that drop Aspire or Spec Kit.
- **G3:** Publish a clear fork path ([TEMPLATE.md](TEMPLATE.md)) and upstream sync manifest ([plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md)) for product repos.

---

## Success Looks Like

- A new fork can build and test from [README.md](README.md) quick start without extra steps.
- Template maintainers can refresh the basic variant using [plan/TEMPLATE_SYNC.md](plan/TEMPLATE_SYNC.md).
- Agents and humans find operating rules in [AGENTS.md](AGENTS.md) and coding rules in [CONVENTIONS.md](CONVENTIONS.md).

---

## Kill Criteria

Not applicable for the template repository itself. Fork owners define product kill criteria in their own `GOALS.md`.

---

## What This Is NOT For

(See also: [SCOPE.md](SCOPE.md))

- Shipping product features in the sample `Acme.Project` placeholder (rename after fork).
- NuGet-first libraries or HTTP client SDKs ([dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template)).
- Prescribing a public documentation site; forks choose product vs contributor docs (see [TEMPLATE.md](TEMPLATE.md) optional documentation strategy).

---

## Documentation audiences

| Channel | Primary reader | Role |
| --- | --- | --- |
| [README.md](README.md) | Evaluators, new contributors | Repository front door: what this is, quick start, layout |
| [TEMPLATE.md](TEMPLATE.md) | Fork owners | Post-**Use this template** checklist |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Template and fork contributors | Verify commands and PR expectations |
| [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), [AGENTS.md](AGENTS.md) | Contributors and coding agents | Product context, conventions, agent operating rules |
| [docs/](docs/README.md) | Contributors needing depth beyond the README | Optional extended docs (no shipped product manual in the template) |
| [plan/](plan/) | Maintainers | Release, PR policy, template sync |

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| (date) | Initial draft from csharp-oss-template | New repository |
| 2025-12-14 | Document full-template maintenance goals and doc audiences | Template repo context |