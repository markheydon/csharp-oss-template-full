# Documentation index

**Audience:** Contributors and fork maintainers working in this repository (not end users of a shipped product).

**Type:** Explanation and pointers (Diátaxis). Task steps for setup live in [TEMPLATE.md](../TEMPLATE.md); commands for contributors live in [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## What belongs here

Add pages under `docs/` when content is too long or too specialised for [README.md](../README.md), and when it serves the audiences named in [GOALS.md](../GOALS.md#documentation-audiences).

| Diátaxis type | Examples for this repo |
| --- | --- |
| Tutorial | First-time fork walkthrough beyond [TEMPLATE.md](../TEMPLATE.md) |
| How-to | Align a product repo with upstream governance ([sync-from-oss-template](../.cursor/commands/sync-from-oss-template.md)) |
| Reference | Solution layout after renaming, CI workflow matrix |
| Explanation | Why optional stacks are devcontainer-only until you add AppHost / Spec Kit assets |

Do not duplicate [AGENTS.md](../AGENTS.md), [CONVENTIONS.md](../CONVENTIONS.md), or [adr/](../adr/README.md).

---

## GitHub Pages

This template does not configure GitHub Pages by default. If you enable Pages from `/docs`, state on this page (and in fork `GOALS.md`) whether the site is for **product** users, **integrators**, or **contributors** so new markdown lands in the right place. See the [document placement guide](../.agents/skills/project-documentation/references/document-placement.md).