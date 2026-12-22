# Documentation

| Page | Content |
| --- | --- |
| [Getting started](getting-started.md) | Using the workflows in a project, pinning versions, repository settings |
| [Release flow](release-flow.md) | `main` / `dev`, release candidates, how versions are computed |
| [release-please](release-please.md) | Inputs, outputs, authentication, configuration files |
| [sync-prerelease-branch](sync-prerelease-branch.md) | Keeping `dev` on top of `main` after a release |
| [python-lint](python-lint.md) | ruff, default rules and overrides |
| [python-typecheck](python-typecheck.md) | ty, mypy or pyright |
| [python-coverage](python-coverage.md) | pytest and coverage, threshold, tests with a database |
| [python-deadcode](python-deadcode.md) | vulture, confidence levels, false positives |
| [scan-gitleaks](scan-gitleaks.md) | gitleaks, what is scanned, allowlists |
| [scan-trivy](scan-trivy.md) | Trivy: fs, config and image scans |
| [lint-helm](lint-helm.md) | Helm chart lint, helm-docs check |
| [lint-helm-schema](lint-helm-schema.md) | Values files against the chart schema |
| [lint-helm-render](lint-helm-render.md) | Rendered manifests against the Kubernetes schemas |
| [release-helm](release-helm.md) | Package and push a chart to an OCI registry |
| [attest-helm](attest-helm.md) | Sign a chart, attach its provenance |
| [bump-helm-chart](bump-helm-chart.md) | Chart version and appVersion bump after a release |
| [build-docker](build-docker.md) | Build and push images, tags, multi-platform |
| [path-filter](path-filter.md) | Run jobs only when their folder changed |
| [status-gate](status-gate.md) | One required check for the whole workflow |
| [Dependency updates](dependency-updates.md) | Dependabot or Renovate, and the shared preset |
| [lint-commits](lint-commits.md) | Conventional Commits check |
| [Troubleshooting](troubleshooting.md) | Errors met while setting things up |

Every input is optional: a workflow called without `with:` uses its defaults.
