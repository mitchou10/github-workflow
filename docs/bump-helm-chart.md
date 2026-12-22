# bump-helm-chart.yml

Writes the new application version in `appVersion`, bumps the chart `version`, regenerates the chart README with
[helm-docs](https://github.com/norwoodj/helm-docs) and commits `chore(chart): release <name> <version>` on the
current branch. Made for a chart that lives next to the code.

```yaml
bump-chart:
  needs: release
  if: needs.release.outputs.release-created == 'true'
  uses: Mitchou10/github-workflow/.github/workflows/bump-helm-chart.yml@v0
  permissions:
    contents: write
  with:
    CHART_PATH: helm
    APP_VERSION: ${{ needs.release.outputs.version }}
```

Full caller with the release and `dev` sync jobs:
[examples/helm/release-caller.yml](../examples/helm/release-caller.yml).

## How the chart version is computed

The chart keeps its own version line: it follows the **size** of the `appVersion` change, not its value.

| `APP_VERSION` | `appVersion` before → after | chart before → after |
| --- | --- | --- |
| patch prerelease | `0.49.0-rc` → `0.49.1-rc` | `0.47.0-rc` → `0.47.0-rc.1` |
| stable after a cycle | `0.49.1-rc` → `0.49.1` | `0.47.0-rc.1` → `0.47.0` |
| new prerelease cycle | `0.49.1` → `0.49.2-rc` | `0.47.0` → `0.47.1-rc` |
| bigger change in a cycle | `0.49.2-rc` → `0.50.0-rc` | `0.47.1-rc` → `0.48.0-rc` |
| stable minor | `0.49.0` → `0.50.0` | `0.47.0` → `0.48.0` |
| empty | unchanged | `0.47.0` → `0.47.1` |

`UPGRADE_TYPE` set to `major`, `minor`, `patch` or `prerelease` replaces this detection.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `CHART_PATH` | `helm` | Directory holding `Chart.yaml` |
| `APP_VERSION` | empty | New `appVersion`. Empty keeps the current one |
| `UPGRADE_TYPE` | `auto` | `auto`, `major`, `minor`, `patch` or `prerelease` |
| `PRERELEASE_IDENTIFIER` | `rc` | Prerelease suffix of the chart version |
| `UPDATE_DOCS` | `true` | Regenerate the chart README with helm-docs |
| `HELM_DOCS_VERSION` | `v1.14.2` | helm-docs version |
| `RUNS_ON` | `["ubuntu-24.04"]` | Runner labels, as a JSON array |

## Outputs

| Output | Description |
| --- | --- |
| `chart-version` | New chart version |
| `previous-chart-version` | Chart version before the bump |
| `commit-sha` | Commit holding the bump: check it out to package the chart |

## Secrets

All optional. `GITHUB_TOKEN` is enough unless branch protection refuses its pushes; then pass
`APP_CLIENT_ID` + `APP_PRIVATE_KEY` (preferred) or `GH_PAT`, with a token allowed to bypass the protection.
A push made with an App or PAT **triggers** the `push` workflows again.

## Limits

- The workflow commits directly to the branch; it does not open a pull request.
- It does not package or publish the chart: chain [release-helm](release-helm.md) with
  `CHECKOUT_REF: ${{ needs.bump-chart.outputs.commit-sha }}`.
