# C# OSS project template (full)

GitHub template for **Mark Heydon**-style open source .NET repositories: governance markdown, agent skills and rules, CI, optional GitHub Releases on tags, Dev Containers / Codespaces, **Aspire**, **Spec Kit**, and xUnit v3 tests. Works for apps, tools, and general OSS code; use a dedicated library or API-client template when NuGet is the primary deliverable.

**Need a lighter scaffold?** Use the [basic template](https://github.com/markheydon/csharp-oss-template) (no Aspire or Spec Kit), or run the remove scripts once after fork then delete them (see [TEMPLATE.md](TEMPLATE.md) and [scripts/README.md](scripts/README.md)).

**Using this template:** click **Use this template** on GitHub, then follow [TEMPLATE.md](TEMPLATE.md).

**HTTP API client SDK?** Start from [dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template) instead (NuGet, typed `HttpClient`, sample console, Pages docs).

## Quick start

In a dev environment with the .NET 10 SDK, or inside the [Dev Container](.devcontainer/devcontainer.json):

```bash
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

## Repository layout

| Path | Purpose |
|------|---------|
| `Repo.slnx`, `src/`, `tests/` | Sample placeholder projects (`Acme.Project`); rename after fork ([TEMPLATE.md](TEMPLATE.md)) |
| `GOALS.md`, `SCOPE.md`, `CONVENTIONS.md` | Context for this template (forks replace goals/scope for their product) |
| `AGENTS.md` | Operating rules for coding agents |
| `CONTRIBUTING.md` | Verify commands and pull request expectations |
| `TEMPLATE.md` | Post-fork setup checklist |
| `docs/` | Optional contributor docs index ([docs/README.md](docs/README.md)) |
| `.agents/skills/` | Agent Skills (`SKILL.md` per folder), including `update-dependencies` for train-aware version bumps |
| `.cursor/rules/`, `.cursor/commands/` | Cursor rules and commands (`update-dependabot`, `sync-from-oss-template` for downstream alignment) |
| `.devcontainer/` | Dev Container (Aspire CLI, Spec Kit feature, and related tooling on the full template) |
| `scripts/remove-*.sh` | **Template scaffolding only** - run once per fork if a stack is unwanted, then delete (see [scripts/README.md](scripts/README.md)) |
| `scripts/verify-no-em-dash.sh` | Long-lived documentation style check |
| `plan/` | Release, PR policy, basic-template sync, upstream manifest |
| `adr/` | Architectural decision records |

Aspire and Spec Kit are ready in the container and agent plugins; add an AppHost or Spec Kit assets in your fork when you need them ([TEMPLATE.md](TEMPLATE.md) sections 3-5).

Private repositories can use the same layout; see [TEMPLATE.md](TEMPLATE.md) (section 5).

## Licence

MIT - see [LICENSE](LICENSE).