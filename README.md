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
2. **Build & Release (`contents: write`, `id-token: write`)**: Merges the caller repository's `.goreleaser.yaml` into a CI overlay under `RUNNER_TEMP` (adding `release.prerelease: auto`, archive SBOMs via Syft, keyless Cosign checksum signing to `*.sigstore.json`, grouped changelog defaults, and collapsible Quick Install / Verify release notes), publishes the GitHub Release, runs a dual-claim `cosign verify-blob` self-check, and uploads all 6 verified binaries as a short-lived workflow artifact.
3. **Publish Catalog Artifact (`contents: read`, `packages: write`)**: Downloads and verifies all 6 compiled binaries, authenticates to the OCI registry using `github.token`, builds and pushes the multi-platform OCI plugin artifact with `scafctl`, resolves its immutable `sha256` digest via `crane`, and refreshes `catalog-index` (non-prerelease versions only, with retry backoff).
4. **Sign OCI Artifact (`packages: write`, `id-token: write`)**: Signs the immutable OCI digest and any non-signature referrers using keyless Cosign (v2.6.x, matching `scafctl`'s verifier) and runs a dual-claim `cosign verify` check.

#### One-Time GHCR Permissions Prerequisite

`plugin-release.yml@v1` authenticates to GHCR with the workflow's built-in `github.token` instead of a personal access token. Before a plugin repository cuts its first release with this workflow, grant it **Write** access under **Package settings -> Manage Actions access** for:

1. The plugin's own GHCR package (`providers/<plugin_name>` or `auth-handlers/<plugin_name>`).
2. The organization catalog index package:
   `https://github.com/orgs/oakwood-commons/packages/container/package/catalog-index/settings`

If the `catalog-index` grant is missing, the `Refresh catalog index` step fails fast with an explicit 403 error pointing to that settings URL.

#### Dual-Claim Cosign Verification

Because `plugin-release.yml@v1` is a public reusable workflow, verifying only `--certificate-identity-regexp` proves *which workflow* ran, not *which plugin repository* called it. Always bind BOTH `--certificate-identity-regexp` AND `--certificate-github-workflow-repository` (plus `--certificate-github-workflow-ref` for a specific tag):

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
  --certificate-identity-regexp "^https://github\.com/oakwood-commons/\.github/\.github/workflows/plugin-release\.yml@refs/tags/v1(\.[0-9]+\.[0-9]+)?$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-github-workflow-repository "oakwood-commons/scafctl-plugin-sleep" \
  --certificate-github-workflow-ref "refs/tags/v0.5.0" \
  "ghcr.io/oakwood-commons/providers/sleep:0.5.0"
```

#### Releasing and Updating the `@v1` Tag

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
- `.github/dependabot.yml` checks for `github-actions` updates weekly so SHA-pinned actions stay current across all downstream plugin releases.
