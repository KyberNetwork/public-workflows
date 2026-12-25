# public-workflows

Reusable GitHub Actions workflows for KyberNetwork **public** Go repositories.

## Rules

- Everything runs on GitHub-hosted `ubuntu-latest`. No self-hosted runners.
- No internal infrastructure: no registries, clusters, cloud identities or remote builders.
- Only `GITHUB_TOKEN`, with least-privilege `permissions:` per job. No `secrets: inherit`.
  A workflow that cannot work with `GITHUB_TOKEN` declares an explicitly named secret; callers pass only that secret.
- Third-party actions are pinned to full commit SHAs.

Pin callers to a release commit SHA with the tag as a comment, e.g. `@<sha> # v1.0.0`. Do not use `@main`.
Release tags `v*` are immutable (cannot be moved or deleted). Enable Dependabot `github-actions` in callers to get bump PRs for new releases.

A caller must grant at least the permissions the called jobs request, otherwise the run fails at startup.

## Workflows

### ci.yaml

golangci-lint, `go test -race -cover`, and on same-repo PRs a coverage diff comment against the base branch.

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: KyberNetwork/public-workflows/.github/workflows/ci.yaml@<sha> # v1.0.0
    permissions:
      contents: read
      pull-requests: write
    with:
      golangci-lint-version: v2.15.0 # optional
      env: '{"CGO_ENABLED":"1"}'    # optional
```

### lint.yaml

golangci-lint only.

```yaml
jobs:
  lint:
    uses: KyberNetwork/public-workflows/.github/workflows/lint.yaml@<sha> # v1.0.0
    permissions:
      contents: read
      pull-requests: read
    with:
      version: v2.14.0
      args: --config=.golangci.yml --timeout=10m
    # Only for repos that still import private Go modules:
    # secrets:
    #   go-private-token: ${{ secrets.GO_PRIVATE_TOKEN }}
```

### release.yaml

Computes the next `vX.Y.Z` tag (explicit `version`, else `#major` / `#minor` / `#patch` in commit
messages since the last tag, else `version_bump`) and creates a GitHub release with generated notes.
Outputs `version`.

```yaml
on:
  workflow_dispatch:
    inputs:
      version_bump:
        type: choice
        options: [patch, minor, major]
        default: patch
      version:
        type: string

jobs:
  release:
    uses: KyberNetwork/public-workflows/.github/workflows/release.yaml@<sha> # v1.0.0
    permissions:
      contents: write
    with:
      service: ${{ github.event.repository.name }}
      version_bump: ${{ inputs.version_bump }}
      version: ${{ inputs.version }}
```

Releases created with `GITHUB_TOKEN` do not trigger `push: tags` workflows. Chain follow-up jobs on
`needs.release.outputs.version` instead.

### pr-bump-go-mod.yaml

Opens a PR in each listed repo (same owner) bumping this module. Writing to other repositories is
not possible with `GITHUB_TOKEN`, so it requires the named secret `bump-token`.

```yaml
jobs:
  bump:
    uses: KyberNetwork/public-workflows/.github/workflows/pr-bump-go-mod.yaml@<sha> # v1.0.0
    permissions:
      contents: read
    with:
      repos: '["repo-a", "repo-b"]'
      version: v1.2.3 # optional, default github.ref_name
    secrets:
      bump-token: ${{ secrets.BUMP_TOKEN }}
      gpg-private-key: ${{ secrets.GPG_PRIVATE }} # optional, signs the commit
      gpg-fingerprint: ${{ secrets.GPG_PUBLIC }}  # optional
```
