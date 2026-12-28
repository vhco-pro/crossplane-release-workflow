# Crossplane toolkit

The [k8s-resources caller](examples/k8s-resources/workflow.yml) invokes the [reusable workflow](.github/workflows/crossplane.yml). The workflow checks the source, uploads the verified bundle, and passes its artifact ID to the release job on stable version tags.

| Component | Purpose |
| --- | --- |
| [CI action](https://github.com/vhco-pro/crossplane-ci-action/blob/a567a3d849c7573a1fcb4b1c36bf49ce5e9ebee8/action.yml) | Validate sources, render examples, run optional scenarios, generate documentation and produce the bundle. |
| [CD action](https://github.com/vhco-pro/crossplane-cd-action/blob/8c529eeb46069b47bc3de514f35e7a4e91030f71/action.yml) | Package the bundle, verify registry content, sign by digest and attach release files. |

## Architecture

![The CI job uploads the checked bundle. On a stable tag the release job downloads that artifact by ID and calls CD.](docs/architecture/architecture.svg)

[Editable draw.io diagram](docs/architecture/architecture.drawio) · [Source references](docs/architecture/brief.md)

## Consumer inputs

Choose a source directory. Detection recognizes a Helm chart, a local Kustomize overlay or plain Crossplane YAML. Kustomize supports local resources and patches inside the source tree. The CI action checks the rendered API definitions, validates requests in `examples/*/request.yaml` and runs Trivy. For pipeline input validation, include the Function definitions that supply their schemas.

| Input | Default | Use |
| --- | --- | --- |
| `source` | Required | Path relative to the repository root |
| `input-kind` | `auto` | `helm`, `kustomize` or `manifests` |
| `format` | `auto` | Helm for a chart, OCI for other sources |
| `suite` | Empty | Optional path relative to the source |
| `emulator` | Empty | `floci` for the queue scenario |
| `repository` | GHCR | Full registry host and repository path |
| `registry-username` | GitHub actor | Username for a custom registry |
| `release` | False | Enable delivery for an exact stable tag |

For a custom registry, pass the `registry-token` secret to the reusable workflow. Release jobs need permission to write packages and release assets and request an OIDC token. The check job requires read access to repository contents.

## Delivery formats

- `helm` packages a chart with the tag version and checks its rendered manifests against the CI bundle.
- `oci` delivers one standard compressed OCI layer containing `install.yaml`.
- `raw` also attaches the plain `install.yaml` to the GitHub Release.
- `xpkg` builds a Crossplane Configuration from the checked manifests and a source `crossplane.yaml` that declares Function dependencies.

The release action signs the registry digest and verifies the workflow identity before calling the GitHub Release action. The signature covers the package through the digest. The documentation archive and checksum list are separate attachments.

## AWS test consumer

The example uses the existing chart's `verify.py`, `documentation.py` and `sqs_emulator.py`. Add the [provider lock](examples/k8s-resources/charts/crossplane-aws-upbound/tests/provider.lock.yaml) and [suite requirements](examples/k8s-resources/charts/crossplane-aws-upbound/tests/requirements.txt) under the chart's `tests/` directory. CI starts Floci on loopback, runs the test and removes the container. The suite uses a disposable Python environment. The two action runners are Go programs.

## Verification boundary

The workflow pins both actions to their review commits. The calling repository's Actions policy must allow these public dependencies. Local tests use a disposable OCI registry and temporary signing keys. Hosted verification covers GitHub's identity service, the target registry, the actual release files and a pinned caller. This branch is available for review. Run `./scripts/check` with actionlint 1.7.12 and Gitleaks 8.21.2.
