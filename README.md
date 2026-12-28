# Crossplane toolkit

The [k8s-resources caller](examples/k8s-resources/workflow.yml) invokes the [reusable workflow](.github/workflows/crossplane.yml). The workflow checks the source, uploads the verified bundle, and passes its artifact ID to the release job on stable version tags.

| Component | Purpose |
| --- | --- |
| [CI action](https://github.com/vhco-pro/crossplane-ci-action/blob/8ce819c837978fce3df8ef856a091441ce701ce6/action.yml) | Validate sources, render examples, run optional scenarios, generate documentation and produce the bundle. |
| [CD action](https://github.com/vhco-pro/crossplane-cd-action/blob/b66000ca2708adda2bcfb450b639d8de59438e17/action.yml) | Package the bundle, verify registry content, sign by digest, optionally attest and attach release files. |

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
| `emulator` | Empty | `floci` for the AWS queue scenario or `floci-az`, `floci-gcp` or `floci-oci` for an `emulator.py` suite |
| `bundle-name` | `crossplane-bundle` | Upload name. Give each chart a distinct name when calling the workflow in a matrix. |
| `repository` | GHCR | Full registry host and repository path |
| `registry-username` | GitHub actor | Username for a custom registry |
| `github-provenance` | False | Record GitHub build provenance for the package digest and release files |
| `release` | False | Enable delivery for an exact stable tag |

For a custom registry, pass the `registry-token` secret to the reusable workflow. The calling job grants `attestations: write`, `contents: write`, `id-token: write` and `packages: write` as the upper bound. The workflow reduces the CI job to `contents: read`.

## Delivery formats

- `helm` packages a chart with the tag version and checks its rendered manifests against the CI bundle.
- `oci` delivers one standard compressed OCI layer containing `install.yaml`.
- `raw` also attaches the plain `install.yaml` to the GitHub Release.
- `xpkg` builds a Crossplane Configuration from the checked manifests and a source `crossplane.yaml` that declares Function dependencies.

The release action signs the registry digest and verifies the workflow identity before calling the GitHub Release action. The signature covers the package through the digest. The documentation archive and checksum list are separate attachments.

The example enables GitHub build provenance for public callers. Private or internal callers need GitHub Enterprise Cloud to enable it. Consumers verify a downloaded file or an `oci://` digest reference with `gh attestation verify` and the calling repository. See the [CD verification instructions](https://github.com/vhco-pro/crossplane-cd-action/blob/b66000ca2708adda2bcfb450b639d8de59438e17/README.md#verify-github-provenance).

## AWS test consumer

The example uses the existing chart's `verify.py`, `documentation.py` and `sqs_emulator.py`. Add the [provider lock](examples/k8s-resources/charts/crossplane-aws-upbound/tests/provider.lock.yaml) and [suite requirements](examples/k8s-resources/charts/crossplane-aws-upbound/tests/requirements.txt) under the chart's `tests/` directory. CI starts Floci on loopback, runs the test and removes the container. The suite uses a disposable Python environment. The two action runners are Go programs.

For an Azure, Google Cloud or Oracle Cloud suite, commit a provider schema lock, at least one example request, and an `emulator.py` test. Crossplane renders the requests and validates the managed resources before giving the test the rendered values and the loopback endpoint. See the [CI action contract](https://github.com/vhco-pro/crossplane-ci-action/tree/feat/crossplane-toolkit#inputs).

## Verification boundary

The workflow pins both actions to their review commits. The calling repository's Actions policy must allow these public dependencies. Local tests use a disposable OCI registry and temporary signing keys. Hosted verification covers GitHub's identity service, the target registry, the actual release files and a pinned caller. This branch is available for review. Run `./scripts/check` with actionlint 1.7.12 and Gitleaks 8.21.2.
