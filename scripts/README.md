# Scripts

## Keep (product and template)

| Script | Purpose |
| --- | --- |
| [`verify-no-em-dash.sh`](verify-no-em-dash.sh) | CI and local check for em dashes in scoped markdown |
| [`export-dev-cert-for-windows-host.sh`](export-dev-cert-for-windows-host.sh) | Export Dev Container HTTPS cert for the Windows host |

## Template scaffolding (delete after use in downstream repos)

These scripts exist so you can **choose optional stacks once** when forking the [full template](https://github.com/markheydon/csharp-oss-template-full). They are **not** part of normal product maintenance.

| Script | When to run |
| --- | --- |
| [`remove-aspire.sh`](remove-aspire.sh) | You do not need Aspire |
| [`remove-spec-kit.sh`](remove-spec-kit.sh) | You do not need Spec Kit |
| [`remove-no-em-dash-ci.sh`](remove-no-em-dash-ci.sh) | You do not want the em-dash CI workflow |

Supporting code lives in [`lib/`](lib/) (used only by the remove scripts).

### After stack decisions are final

In a **product repository** (not `csharp-oss-template-full` itself), delete:

- `scripts/remove-aspire.sh`, `scripts/remove-spec-kit.sh`, `scripts/remove-no-em-dash-ci.sh`
- `scripts/lib/`
- [`.github/workflows/verify-stack-scripts.yml`](../.github/workflows/verify-stack-scripts.yml)

Then trim references in `README.md`, `AGENTS.md`, and `TEMPLATE.md`. Do not document remove scripts in `GOALS.md` or `SCOPE.md`.

The **full template** and [basic template sync](../plan/TEMPLATE_SYNC.md) keep these scripts for maintainers.