# kubectl Docker Image

[![Publish Docker Image](https://github.com/heyvaldemar/kubectl-docker/actions/workflows/publish.yml/badge.svg?branch=main)](https://github.com/heyvaldemar/kubectl-docker/actions/workflows/publish.yml)
[![Docker Pulls](https://img.shields.io/docker/pulls/heyvaldemar/kubectl.svg)](https://hub.docker.com/r/heyvaldemar/kubectl)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/heyvaldemar/kubectl-docker/badge)](https://scorecard.dev/viewer/?uri=github.com/heyvaldemar/kubectl-docker)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/15978/badge)](https://www.bestpractices.dev/projects/15978)
[![Licences: MIT, Apache-2.0](https://img.shields.io/badge/licences-MIT%20%7C%20Apache--2.0-blue.svg)](#licences)

kubectl for pipelines and Helm hooks: one Kubernetes minor per tag, rebuilt every week, signed, and laid out like `bitnami/kubectl`, so a chart written for that image runs on this one unchanged. Not affiliated with or endorsed by the Kubernetes project or Broadcom (Bitnami).

`bitnami/kubectl` has published one tag since August 2025: `latest`. Its versioned tags stopped at 1.33.4 on 2025-08-22 and live on, unmaintained, as `bitnamilegacy/kubectl`, pulled 21.6 million times by 2026-10-26. A chart or pipeline that pinned `bitnami/kubectl:1.33` stopped receiving security fixes that day, and one that switched to `latest` now gets whatever kubectl minor ships next, which kubectl's one-minor version skew policy does not promise will talk to its cluster.

```bash
docker run --rm heyvaldemar/kubectl:1.38 version --client
docker run --rm -v ~/.kube/config:/.kube/config:ro heyvaldemar/kubectl:1.38 get nodes
```

In a chart that used `bitnami/kubectl:<version>`, change the repository and pick the minor of your cluster:

```yaml
image:
  repository: heyvaldemar/kubectl
  tag: "1.38"
```

## Tags

| Tag | What it is | Moves |
|---|---|---|
| `1.38`, `1.37`, `1.36` | the three newest Kubernetes minors, the window upstream supports | every week and on every change here, with the minor's current patch release and Debian's security updates; never to another minor |
| `1.38.0` | one patch release | every week, with Debian's security updates, while it is its minor's current patch |
| `latest` | the newest minor | as `1.38`, and to the next minor the week it ships |

Every tag moves, so a pinned tag keeps receiving security fixes. For an image that never changes, pin its digest:

```bash
docker buildx imagetools inspect heyvaldemar/kubectl:1.38 --format '{{.Manifest.Digest}}'
```

A minor that falls out of the newest three keeps its last image and stops moving. Images are `linux/amd64` and `linux/arm64`.

## A drop-in for bitnami/kubectl

Charts depend on how the image runs, not only on kubectl. This one keeps what `bitnami/kubectl` did:

- the user, `1001` with group `0`, so it also runs under an arbitrary UID in group 0 (OpenShift);
- the entrypoint `kubectl` and the command `--help`, so `args: ["get", "pods"]` works as it did;
- `HOME=/`, with `/.kube` writable by group 0, so a kubeconfig mounted at `/.kube/config` is found and kubectl's discovery cache works;
- the tools hooks call: bash, jq, yq, git, tar, gzip, envsubst, openssl, base64, ps, pgrep, kill; no curl or wget, as there;
- its paths, as links: `/opt/bitnami/kubectl/bin/kubectl` and `/opt/bitnami/common/bin/yq` run.

**It is checked, not claimed.** `tests/drop-in-test.sh` runs on every build against the last versioned Bitnami image, `bitnamilegacy/kubectl:1.33.4`: the same user, entrypoint, command and `HOME`, the same calls a hook makes, and every executable on its `PATH` on this one's. The ones that are not here are named in [`tests/drop-in-absent.tsv`](tests/drop-in-absent.tsv), each with its reason: Bitnami's own package scripts, and tools Debian 13 no longer ships in its slim base (`apt-key`, `adduser`, util-linux extras). The test fails on any absence without a reason.

A hook that calls only kubectl does not need this image. The Kubernetes project publishes `registry.k8s.io/kubectl:v1.38.0`: kubectl and nothing else, no shell. Use that one. This image is for hooks that run `bash -c` with jq, yq or envsubst around kubectl.

## Nothing you used yesterday disappears today

Before anything is published, each build is compared with the image already published under its tag (`scripts/contract-test.sh`): every executable on its `PATH`, its user, `HOME`, working directory, entrypoint and command, and kubectl on the tag's minor and no older. A removal has to be named in `tests/contract-removed.tsv` and in the changelog. Each test is shown the breaks it exists for (`tests/plants.tsv`, run in CI): the image running as root, jq or the procps tools left out, a Bitnami path gone, `/.kube` not writable, another entrypoint, `HOME` moved, a yq binary with another checksum, a kubectl that is not the version the image says, a program added without its licence.

## Supply chain

- Debian 13 slim, pinned by digest.
- kubectl verified against the sha256 dl.k8s.io publishes beside it; yq against the sha256 from its release's own checksums file, pinned in the `Dockerfile`. Neither is installed if it does not match.
- Every published digest is signed with cosign, keyless, by this repository's workflow, with one exception: the image `1.36` and `1.36.6` named on 5 November 2026 from 15:38 to 17:07 UTC (`sha256:f6f9dc5ef80f…`, no tag names it now), whose signing was skipped when cosign could not be installed. See the CHANGELOG. A tag never names an unsigned image: the build pushes by digest with no tag, the image is signed, then attested, its signature is checked on Docker Hub, and only then do the tags point at it; a run that cannot sign names nothing. Afterwards every tag is read back from Docker Hub, and the run fails if the digest it names has no signature that verifies as this workflow. Before anything is published, a `signing` job runs the same steps on a local registry with each failure planted (the attestation failing, signing failing or silently skipped, so that no tag is created and `latest` stays on the earlier signed image, a tag moved to an image this workflow did not sign). BuildKit attaches an SPDX SBOM and SLSA provenance, an SPDX and a CycloneDX SBOM and an OpenVEX document are attached as signed attestations (see below), and build provenance is attested in [GitHub Attestations](https://github.com/heyvaldemar/kubectl-docker/attestations).
- Trivy scans every published line and reports CRITICAL and HIGH fixable findings to the Security tab.
- Every GitHub Action is pinned to a commit SHA, except the SLSA generator that `release-assets.yml` and `publish.yml` call by tag (`@v2.1.0`), because it verifies its own reference at run time and refuses a SHA. `publish.yml` hands it the Docker Hub token, as it does `docker/login-action`: the generator needs to write the provenance next to the image.

### Verifying signatures, SBOMs and the VEX

Everything below runs on a machine that has nothing from this repository. Install [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), [slsa-verifier](https://github.com/slsa-framework/slsa-verifier#installation), [grype](https://github.com/anchore/grype#installation) and `jq`. The commands are the ones [`scripts/verify-release.sh`](scripts/verify-release.sh) runs, and a test fails if this page and the script disagree. Images published before the release that follows 1.0.5 carry the signature but not the SBOM and VEX attestations; `cosign verify-attestation` finds nothing on them.

Name the tag, and the three digests it points at:

```bash
IMAGE=heyvaldemar/kubectl
TAG=1.38
ISSUER=https://token.actions.githubusercontent.com
SOURCE=github.com/heyvaldemar/kubectl-docker
BRANCH=main
ID_REGEXP='^https://github.com/heyvaldemar/kubectl-docker/.github/workflows/publish.yml@refs/(heads/main|tags/v.+)$'
INDEX="$(docker buildx imagetools inspect "$IMAGE:$TAG" --format '{{.Manifest.Digest}}')"
AMD64="$(docker buildx imagetools inspect "$IMAGE:$TAG" --raw | jq -r '.manifests[] | select(.platform.os == "linux" and .platform.architecture == "amd64") | .digest')"
ARM64="$(docker buildx imagetools inspect "$IMAGE:$TAG" --raw | jq -r '.manifests[] | select(.platform.os == "linux" and .platform.architecture == "arm64") | .digest')"
```

**The signature.** It must verify as this repository's `publish.yml`, on `main` or on a release tag, and nothing else:

```bash
cosign verify "$IMAGE:$TAG" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
```

**The signature and the attestations on each architecture.** Each architecture's image carries its own signature. The SBOMs (`spdxjson`, `cyclonedx`) and the VEX (`openvex`) are attestations signed by the same identity:

```bash
for DIGEST in "$AMD64" "$ARM64"; do
  cosign verify "$IMAGE@$DIGEST" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
  for TYPE in spdxjson cyclonedx openvex; do
    cosign verify-attestation "$IMAGE@$DIGEST" --type "$TYPE" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
  done
done
cosign verify-attestation "$IMAGE@$INDEX" --type openvex --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
```

**The SLSA provenance.** It must tie each digest to this source repository and its `main` branch. The provenance is made by `slsa-github-generator` in a job of its own and attached to the digest as a signed attestation; `slsa-verifier` needs no GitHub login:

```bash
slsa-verifier verify-image "$IMAGE@$INDEX" --source-uri "$SOURCE" --source-branch "$BRANCH"
```

**The scanner, with and without the VEX.** The VEX is a file you can take out of the attestation (the newest, if a re-run attached more than one):

```bash
cosign verify-attestation "$IMAGE@$AMD64" --type openvex --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER" | jq -rs '.[-1].payload' | base64 -d | jq '.predicate' > vex.openvex.json
grype "$IMAGE@$AMD64"
grype "$IMAGE@$AMD64" --vex vex.openvex.json
```

**What the VEX says, and what it does not.** This image is Debian 13 slim with kubectl, yq and the tools hooks call by name, so nothing in it can honestly be called out of the execute path, and **no finding is called `not_affected`**: that status needs a check that runs on every image, and this image has none. Each finding the scanner reports is `affected`, with the action that follows: no fix exists in Debian yet, a fix exists in Debian (it reaches the image with the Monday rebuild for the packages the `Dockerfile` installs, and with the base image's pin, which moves by a pull request, for the rest), or a fix exists in kubectl (the Monday rebuild takes the newest patch release) or in yq (its pin moves by a pull request). None is left `under_investigation`. The rules are in [`vex/decisions.json`](vex/decisions.json), the generator is [`scripts/make-vex.py`](scripts/make-vex.py), and a test plants each rule it exists for. The VEX does not shorten the scanner's list; it says what is done about each finding. To read an SBOM, take `.predicate` out of the `spdxjson` or `cyclonedx` attestation the way the VEX is taken out above.

## Build it yourself

```bash
docker build --build-arg KUBE_VERSION=v1.38.0 -t kubectl:local .
./scripts/smoke-test.sh kubectl:local
./tests/licences-test.sh kubectl:local
./tests/drop-in-test.sh kubectl:local
./scripts/contract-test.sh kubectl:local heyvaldemar/kubectl:1.38 1.38
```

`KUBE_VERSION` is required; the build refuses to guess.

## Licences

The image is labelled `MIT AND Apache-2.0`. Whose is what:

| What | Licence | Where the text is |
|---|---|---|
| This repository: the `Dockerfile`, the scripts, the tests | MIT | [LICENSE](LICENSE) |
| kubectl, from the Kubernetes project | Apache-2.0 | `/licenses/kubectl` in the image |
| [yq](https://github.com/mikefarah/yq), by Mike Farah | MIT | `/licenses/yq` in the image |
| Debian's packages, `git`, `jq` and `openssl` among them | each its own | `/usr/share/doc/<package>/copyright` in the image |

`tests/licences-test.sh` runs on every build. It fails when a program that neither Debian's base image nor a package brought has no licence in the image, or when the label names other licences than the ones there.

## Bugs, changes and vulnerabilities

Report a bug or ask for a change in [issues](https://github.com/heyvaldemar/kubectl-docker/issues). Pull requests are welcome: every test above runs on them before anything can merge. Report a vulnerability privately, as [SECURITY.md](SECURITY.md) describes.

## Related

[heyvaldemar/aws-kubectl](https://hub.docker.com/r/heyvaldemar/aws-kubectl) is the same idea with the AWS CLI beside kubectl, for EKS pipelines, and the same weekly lines (`kube-1.38`).

---

## About the maintainer

<div align="center">

**Maintained by [Vladimir Mikhalev](https://github.com/heyvaldemar)** · Docker Captain · CNCF Ambassador · IBM Champion · AWS Community Builder

[YouTube](https://www.youtube.com/channel/UCf85kQ0u1sYTTTyKVpxrlyQ?sub_confirmation=1) · [Blog](https://heyvaldemar.com) · [LinkedIn](https://www.linkedin.com/in/heyvaldemar/)

</div>
