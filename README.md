# hello-world-platform-manifests

Kubernetes manifests for [hello-world-platform-app](https://github.com/TheMallards/hello-world-platform-app). This repo is what the platform deploys: the deploy repo uses it as a Kustomize remote base, pinned to one of this repo's release tags.

## Files

| File | Purpose |
|---|---|
| `kustomization.yaml` | Kustomization root. Lists the manifests below; the deploy repo points at this repo root |
| `deployment.yaml` | Runs the app image (pinned version), port `8080`, `/healthz` probes, resource requests and limits |
| `service.yaml` | `ClusterIP` Service, port `80` to the container's `8080` |
| `version.txt`, `CHANGELOG.md` | Maintained by release-please |
| `release-please-config.json`, `.release-please-manifest.json` | release-please config |

There is no `namespace:` in the manifests. The Argo Application sets the destination namespace (the app name, created with `CreateNamespace=true`).

Render it locally:

```bash
kubectl kustomize .
```

## Releases

Releases are made by [release-please](https://github.com/googleapis/release-please) from conventional commit PR titles (`feat:`, `fix:`, ...):

1. Merging a `feat:` or `fix:` PR to `main` opens or updates a release PR with the version bump and changelog.
2. Merging the release PR creates the `vX.Y.Z` tag and a GitHub release.

PR titles must be conventional commits; the PR Checks workflow enforces it and also runs `kubectl kustomize .`, so a broken manifest fails before a tag is cut.

release-please gets its token from [Octo-STS](https://github.com/octo-sts/app) (trust policy in `.github/chainguard/release-please.sts.yaml`) instead of `GITHUB_TOKEN`, so release PRs run the PR checks.

This repo's versions are independent of the app's image versions.

## Ship a new image version

1. Release the app. That publishes `ghcr.io/themallards/hello-world-platform-app:X.Y.Z`.
2. Open a PR here changing the image tag in `deployment.yaml` to `X.Y.Z`, titled e.g. `feat: bump hello-world to X.Y.Z`.
3. Merge the release PR here. That creates tag `vA.B.C`.
4. Bump `?ref=vA.B.C` in the deploy repo.

## Onboarding form

Give the onboarding form this repo and one of **this repo's** release tags (`vA.B.C`, see [Releases](https://github.com/TheMallards/hello-world-platform-manifests/releases)), not the image version.
