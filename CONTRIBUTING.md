# Contributing

This repository is the **full** C# OSS template. The [basic template](https://github.com/markheydon/csharp-oss-template) is refreshed from here; see [plan/TEMPLATE_SYNC.md](plan/TEMPLATE_SYNC.md).

The `scripts/remove-*.sh` scripts and `scripts/lib/` are **template maintainer tooling** (fork scaffolding and basic-template generation). Downstream product repos should delete them after optional-stack decisions are final; see [scripts/README.md](scripts/README.md).

Read [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), [VERSIONING.md](VERSIONING.md), and [docs/README.md](docs/README.md) when adding extended documentation.

## Development

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Repo.slnx --verify-no-changes
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

For documentation-only or mixed changes, run `bash scripts/verify-no-em-dash.sh` to guard against em dashes in product-scope markdown.

## Pull requests

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

By participating, you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
