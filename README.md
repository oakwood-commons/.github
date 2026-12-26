# Oakwood Commons `.github`

Organization-wide defaults and reusable GitHub Actions workflows for Oakwood Commons repositories.

## Reusable Workflows

### `plugin-release.yml@v1`

Builds, releases, publishes, and signs `scafctl` provider and auth-handler plugins across all 6 target platforms (`linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`, `windows/arm64`).

#### Caller Example

Add `.github/workflows/release.yaml` in a plugin repository:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions: {}

jobs:
  release:
    uses: oakwood-commons/.github/.github/workflows/plugin-release.yml@v1
    permissions:
      contents: write
      packages: write
      id-token: write
    with:
      plugin_name: sleep
      plugin_kind: provider
```

#### Inputs

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `plugin_name` | `string` | Yes | - | Catalog plugin name (lowercase alphanumeric and hyphens, matching `^[a-z0-9][a-z0-9-]*$`). |
| `plugin_kind` | `string` | Yes | - | Plugin kind: `provider` or `auth-handler`. |
| `catalog_registry` | `string` | No | `oci://ghcr.io/oakwood-commons` | Target OCI catalog registry URL (`oci://...` without trailing slash). |
| `scafctl_version` | `string` | No | `latest` | `scafctl` release tag to install (`vX.Y.Z`) or `latest`. |

#### Pipeline Stages

1. **Verify (`contents: read`)**: Validates workflow inputs and semver tag ref (`refs/tags/vX.Y.Z[-prerelease]`), then runs `go test -race -count=1 ./...`.
2. **Build & Release (`contents: write`, `id-token: write`)**: Merges the caller repository's `.goreleaser.yaml` into a CI overlay under `RUNNER_TEMP` (adding `release.prerelease: auto`, archive SBOMs via Syft, keyless Cosign checksum signing to `*.sigstore.json`, `scafctl`-styled grouped changelog headings with icon defaults and plain-title normalization, a `Full Changelog` link, and collapsible `Quick Install / Upgrade` and `Verify Checksums & Cosign Signature` release notes), publishes the GitHub Release, runs a dual-claim `cosign verify-blob` self-check, and uploads all 6 verified binaries as a short-lived workflow artifact.
3. **Publish Catalog Artifact (`contents: read`, `packages: write`)**: Downloads and verifies all 6 compiled binaries, authenticates to the OCI registry using `github.token`, builds and pushes the multi-platform OCI plugin artifact with `scafctl`, and resolves its immutable `sha256` digest via `crane`.
4. **Sign OCI Artifact (`id-token: write`, `packages: write`)**: Calls `oakwood-commons/scafctl/.github/workflows/sign-plugin.yml@sign-plugin/v1` to sign the immutable OCI digest and any non-signature referrers using keyless Cosign (v2.6.x) and verify the signature against `scafctl`'s trusted signing identity.
5. **Verify OCI Signature (`contents: read`, `packages: read`)**: Runs after `sign-catalog` succeeds (for both prerelease and stable tags) and performs a dual-claim `cosign verify` binding the signing workflow identity, OIDC issuer, caller repository (`--certificate-github-workflow-repository`), and release tag (`--certificate-github-workflow-ref`) on the immutable OCI digest.
6. **Refresh Catalog Index (`contents: read`, `packages: write`)**: Runs after `verify-catalog` succeeds (skipped on prerelease tags) so an index refresh failure can never leave a published artifact unsigned; authenticates with `github.token`, refreshes `catalog-index` with retry backoff, and verifies via `scafctl catalog index show` that the published index contains the released plugin with `latestVersion` equal to or newer than the released version (failing loudly if GHCR package enumeration silently fell back to a stale index).

#### One-Time GHCR Permissions Prerequisite

`plugin-release.yml@v1` authenticates to GHCR with the workflow's built-in `github.token` instead of a personal access token. Before a plugin repository cuts its first release with this workflow, grant it **Write** access under **Package settings -> Manage Actions access** for:

1. The plugin's own GHCR package (`providers/<plugin_name>` or `auth-handlers/<plugin_name>`).
2. The organization catalog index package:
   `https://github.com/orgs/oakwood-commons/packages/container/package/catalog-index/settings`

If the `catalog-index` grant is missing, the `Refresh Catalog Index` job fails fast with an explicit 403 error pointing to that settings URL (after the plugin OCI artifact has already been signed).

#### Dual-Claim Cosign Verification

Because `plugin-release.yml@v1` (checksums) and `sign-plugin.yml@sign-plugin/v1` (OCI artifacts) are public reusable workflows, verifying only `--certificate-identity-regexp` proves *which workflow* ran, not *which plugin repository* called it. Always bind BOTH `--certificate-identity-regexp` AND `--certificate-github-workflow-repository` (plus `--certificate-github-workflow-ref` for a specific tag):

```bash
# Verify GitHub Release checksums
cosign verify-blob \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp "^https://github\.com/oakwood-commons/\.github/\.github/workflows/plugin-release\.yml@refs/tags/v1(\.[0-9]+\.[0-9]+)?$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-github-workflow-repository "oakwood-commons/scafctl-plugin-sleep" \
  --certificate-github-workflow-ref "refs/tags/v0.5.0" \
  checksums.txt

sha256sum --ignore-missing -c checksums.txt

# Verify OCI catalog artifact
cosign verify \
  --certificate-identity-regexp "^https://github\.com/oakwood-commons/scafctl/\.github/workflows/sign-plugin\.yml@refs/tags/sign-plugin/v[0-9]+$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-github-workflow-repository "oakwood-commons/scafctl-plugin-sleep" \
  --certificate-github-workflow-ref "refs/tags/v0.5.0" \
  "ghcr.io/oakwood-commons/providers/sleep:0.5.0"
```

### `go-lib-release.yml@v1`

Publishes `scafctl`/`kvx`-styled GitHub Releases for pure Go library repositories (such as `celexp`, `scafctl-plugin-sdk`, `httpc`, and `event-reactor`) with grouped Conventional Commit changelogs, Go module quick-install instructions, and `pkg.go.dev` documentation links.

#### Caller Example

Add `.github/workflows/release.yaml` in a Go library repository:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions: {}

jobs:
  release:
    uses: oakwood-commons/.github/.github/workflows/go-lib-release.yml@v1
    permissions:
      contents: write
```

Repositories with a custom Go module path or documentation site can pass optional inputs under `with:`:

```yaml
    with:
      module_path: github.com/oakwood-commons/celexp
      docs_url: https://pkg.go.dev/github.com/oakwood-commons/celexp
```

#### Inputs

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `module_path` | `string` | No | `""` | Go module import path; defaults to the `module` directive parsed from `go.mod`. |
| `docs_url` | `string` | No | `""` | Documentation URL override (`https://...`); defaults to `https://pkg.go.dev/<module_path>@<tag>`. |
| `run_govulncheck` | `boolean` | No | `true` | Run `govulncheck ./...` during pre-release verification. |
| `verify_main_ancestor` | `boolean` | No | `true` | Verify the tagged commit is an ancestor of `origin/main` before publishing. |

#### Pipeline Stages

1. **Verify (`contents: read`)**: Validates workflow inputs (`module_path`, `docs_url`) and semver tag ref (`refs/tags/vX.Y.Z[-prerelease]`), optionally verifies the tagged commit is an ancestor of `origin/main`, requires a root `go.mod` (parsing `module` when `module_path` is empty and reading the Go version for setup), and runs `go test -race -count=1 ./...` plus optional `govulncheck ./...`.
2. **Publish Release (`contents: write`)**: Resolves the previous ancestor semver tag (preferring the highest prior stable tag for stable releases), collects non-merge commits and GitHub `@login` handles, groups Conventional Commits into `scafctl`/`kvx`-styled changelog sections (with a `Maintenance` fallback for chore-only patch releases), prepends the collapsible Go Module quick-install snippet and documentation link, and idempotently creates or updates the GitHub Release (marking prerelease tags as `--prerelease` and stable tags as `--latest`).

### `go-ci.yml@v1`

Runs standardized Go CI checks (`DCO`, `Lint`, `Test`, and optional `scafctl` plugin `Validate`) for Oakwood Commons Go repositories and `scafctl` plugins.

#### Caller Example

Add `.github/workflows/ci.yaml` in a plugin repository (omit `paths-ignore` so docs-only PRs never hang on required status checks):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    name: CI
    uses: oakwood-commons/.github/.github/workflows/go-ci.yml@v1
    permissions:
      contents: read
    with:
      plugin_name: sleep
      plugin_kind: provider
```

For standard (non-plugin) Go repositories, omit `plugin_name` and `plugin_kind` so only `CI / DCO`, `CI / Lint`, and `CI / Test` run. Callers uploading coverage to Codecov on `push` can optionally pass `secrets: { CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }} }`.

#### Inputs

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `plugin_name` | `string` | No | `""` | Catalog plugin name (matching `^[a-z0-9][a-z0-9-]*$`). When non-empty, enables the `Validate` job. |
| `plugin_kind` | `string` | No | `provider` | Plugin kind: `provider` or `auth-handler`. |
| `binary_name` | `string` | No | `""` | Binary name under `./cmd/<binary_name>/` (defaults to the caller repository name). |
| `golangci_lint_version` | `string` | No | `v2.15.0` | `golangci-lint` version passed to `golangci-lint-action`. |
| `cross_compile` | `boolean` | No | `true` | Verify `CGO_ENABLED=0` cross-compilation for `linux/arm64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`, and `windows/arm64`. |
| `run_govulncheck` | `boolean` | No | `true` | Run `govulncheck` against `./...`. |
| `codecov` | `boolean` | No | `true` | Upload `coverage.out` to Codecov on `push` events (`fail_ci_if_error: false`). |
| `scafctl_version` | `string` | No | `latest` | `scafctl` release tag to install (`vX.Y.Z`) or `latest` (used by `Validate`). |

#### Emitted Status Checks

When invoked from a caller job named `CI` (`name: CI`), GitHub emits these parallel check names for branch protection rulesets:

- `CI / DCO` (`pull_request` only): Verifies every non-merge commit in the PR carries a `Signed-off-by:` trailer.
- `CI / Lint`: Runs `gofmt -s -l .`, `golangci-lint`, `go mod tidy` cleanliness check, and `goreleaser check` (when `.goreleaser.yaml` or `.goreleaser.yml` exists).
- `CI / Test`: Runs `go build ./...`, optional cross-OS compilation, `go test -race -shuffle=on -count=1` with atomic coverage, optional `govulncheck`, and optional Codecov upload on `push`.
- `CI / Validate` (only when `plugin_name` is set): Installs `scafctl`, caches `~/.cache/scafctl/plugins`, self-bootstraps the PR's compiled plugin binary into the local catalog (`99.0.0`), and validates `actions.yaml` (`scafctl validate` plus `format-check` if defined) and `examples/solution.yaml` (`scafctl validate`) when present.

> **CodeQL:** Static security scanning for Go repositories is configured via GitHub CodeQL Default Setup (Go) rather than a custom workflow file.

## Releasing and Updating the `@v1` Tag

Callers pin the floating major tag `@v1`, while every release also gets an immutable semver tag (`v1.x.y`). After merging a change to `main` (and confirming `actionlint` and `zizmor` pass):

```bash
git checkout main
git pull origin main

# 1. Create and push an immutable semver tag
git tag -s v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0

# 2. Move the floating v1 major tag (admin-only under tag protection)
git tag -s -f v1 -m "Update v1 to v1.0.0" v1.0.0^{commit}
git push --force origin refs/tags/v1
```

## CI & Maintenance

- `.github/workflows/ci.yml` runs `actionlint` (with `shellcheck`) and `zizmor` on every push and pull request targeting `main`.
- Centralized Renovate (`oakwood-commons/renovate`) manages `github-actions` updates so SHA-pinned actions stay current across all reusable workflows and downstream plugin releases.
