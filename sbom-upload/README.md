SPDX to Dependency Graph Action

This action uses [Trivy](https://github.com/aquasecurity/trivy) to generate an SPDX 2.3 JSON SBOM from the checked-out repository and uploads it to GitHub's dependency submission API. This lets you quickly receive Dependabot alerts for package manifests.

Trivy catalogs dependencies from the actual package manifests (e.g. `go.mod`/`go.sum`, lockfiles), so the submitted SBOM only contains dependencies that are actually pinned and used by the project. This avoids false-positive Dependabot alerts for modules that only appear in the transitive module graph (e.g. `go list -m all` graph-only requirements) without losing test or dev dependencies.

More information available in [spdx-dependency-submission](https://github.com/marketplace/actions/spdx-dependency-submission-action)


#### Example using as a Workflow

```yaml
name: SBOM upload
on:
  workflow_dispatch:
  push:
    branches: ["main"]
jobs:
  SBOM-upload:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: write
    steps:
      - name: 'SBOM upload'
        uses: greenbone/actions/sbom-upload@v3
```

## Inputs

| Name                      | Description                                                                                        |          |
|---------------------------|----------------------------------------------------------------------------------------------------|----------|
| git-user                  | Git user name for commit, set only if autocommit is desired. Default: empty                        | Optional |
| git-user-email            | Git user email for commit, set only if autocommit is desired. Default: empty                       | Optional |
| token                     | Github token for commit, set only if autocommit is desired. Default: github.token                  | Optional |
| bypass-branch-protection  | Branch name to bypass protection for admin user, set only if autocommit is desired. Default: empty | Optional |
