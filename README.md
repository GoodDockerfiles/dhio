![dhio](assets/_dhio_logo_image.png)

# dhio

## What is It?

`dhio` is like the [`apko`](https://github.com/chainguard-dev/apko) container image builder and the [`melange`](https://github.com/chainguard-dev/melange) APK package builder combined into one. It can also build [Docker Sandbox Kits](https://docs.docker.com/sandboxes/kits/author/).

`dhio` takes its name from `apko`, replacing `apk` with `dhi` for Docker Hardened Images. It builds Debian 12 and Debian 13 [DHI Catalog](https://github.com/docker-hardened-images/catalog) definitions into OCI images as a standalone CLI, without BuildKit, a daemon or root. 

Get the current version of `dhio` from the [latest release page](https://github.com/GoodDockerfiles/dhio/releases/latest).

For more Docker Hardened Image internals read the [DHI Image Guide](DHI_IMAGES.md).

## How to Build an Image

```bash
# Build the upstream Python 3.14 runtime for your host architecture and run it
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --output-tar python.tar --tag local/dhi-python:3.14
docker load -i python.tar && docker run --rm local/dhi-python:3.14 python3 --version

# Prefetch payloads and save a version 2 lockfile for offline replay
dhio lock examples/docker-hardened-images/python/python-3.14-debian13.yaml -o python-3.14.lock.json
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --lockfile python-3.14.lock.json --offline --output-image-dir ./out
```

The [Python 3.14 examples](USAGE.md#51-build-python-314-on-debian-12-and-debian-13) compare the legacy Debian 12 OCI artifact with the Debian 13 packages.

The default cache now lives under `dhio` in your OS user cache directory. To reuse existing downloads, pass `--cache-dir` with your previous cache path. The CLI and Go package use the new name in local image metadata and lockfile tool identifiers. Local image digests can therefore change even with the same inputs.

Keep a trusted lockfile, the populated cache, local definition and any context files together. Regenerate version 1 locks with `dhio lock`. For catalog-relative file sources, pass `--context-dir /path/to/catalog` on both commands. Use a new or empty layout directory. To replace an existing OCI layout and keep its backup, pass `--replace-layout`.

## How to Build a Package

The [Package Build Guide](DHI_PACKAGES.md) covers recipe fields, container execution, offline builds, Debian installation, OCI imports and lockfile replay.

This example creates a Debian package and an OCI filesystem artifact for amd64 and arm64. It works offline without a daemon.

```bash
dhio package build examples/greeting-package.yaml --offline --output-dir ./greeting
printf 'image: local/example\ncontents:\n  packages: [dhio-greeting]\n' > greeting-image.yaml
dhio build greeting-image.yaml --package-dir ./greeting \
  --debian-fallback=false --offline --output-image-dir ./greeting-image
```

To compile the Claude Sandbox Kit's clipboard bridge independently, select a Linux worker explicitly.

```bash
dhio package build examples/docker-hardened-images/claude/clipboard-bridge.yaml \
  --runner docker --output-dir ./bridge
```

The worker runs tests and cross-compiles inside a pinned container with networking disabled. No BuildKit frontend is involved. [Package build options](USAGE.md#package-builds) cover recipe fields, local installation, SBOMs and limitations. The [Claude walkthrough](SANDBOX_KITS.md#build-the-clipboard-bridge-from-source) shows how to replace the dependency on Docker's published Claude image.

## Compose and Extend an Image

The same inputs work on `inspect`, `resolve`, `lock` and `build`. A native fragment can carry files, packages and runtime settings. Order matters when combining it with a local `dhictl customization create` YAML file.

```bash
cat > app.yaml <<'YAML'
environment:
  PYTHONUNBUFFERED: "1"
work-dir: /app
paths:
  - type: file
    path: /app/main.py
    content: 'print("Hello from dhio")'
cmd: [python3, /app/main.py]
YAML

dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml --mixin app.yaml --merged
dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml --mixin-dhictl-customization changes.yaml \
  --mixin app.yaml --platform linux/amd64 --expanded

# Select an already published base instead of rebuilding its catalog definition.
base=dhi.io/python:3.14-debian13
dhio resolve --base-image "$base" --mixin app.yaml --platform linux/amd64 --plan > app.lock
dhio build --base-image "$base" --mixin app.yaml --platform linux/amd64 \
  --offline --lockfile app.lock --output-image-dir ./app-image
dhio inspect --inventory --base-image "$base" --platform linux/amd64 \
  --offline --lockfile app.lock > base-inventory.json
```

A prebuilt base keeps its layer bytes, OS identity and unspecified runtime settings. The lock records the registry resolution and selected platform manifest. Keep the exact base reference when replaying. Inventory reports the observed OS, dpkg packages, recorded file owners, executables without owners and published Kit metadata when present. An inherited package with unknown origin stays `unknown`. The advisory field is a detection hint. It does not establish scanner database coverage.

`resolve --plan` and `lock` assemble an image in temporary storage and discard it after validation. Allow the same disk space and processing time as a build. Neither command publishes or loads an image. Plain `resolve` is the faster option for checking package selection.

Check each platform's `effects` for added, modified and removed paths, affected package owners, runtime settings and completed checks. The `advisories` section separates the OS and its compatibility identifiers from counts by package origin. For example, a DHI base can gain a Debian package while its inherited packages remain unattributed. For newly selected packages, `packages[].evidence` records the repository index and signing evidence.

Package additions use the installed database as fixed constraints. For example, put `contents: {packages: [figlet]}` in a native fragment to add Debian figlet to the Python runtime. This requires a supported Debian 13 or Debian-based DHI 13 image with installed dpkg state. Upgrades, removals, account database changes, conflicting files and unmodeled maintainer effects require rebuilding from a definition. Supply additional repositories and trusted keys explicitly.

## Publish and Load Image

```bash
# Push both platforms and load just one into Docker.
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --mixin app.yaml --platform linux/amd64,linux/arm64 \
  --push registry.example.org/team/app:v1 --load docker \
  --load-platform linux/arm64 --tag local/app:v1

# Load directly into a different local image store.
dhio build --base-image "$base" --mixin app.yaml --load podman --tag local/app:v1
dhio build --base-image "$base" --mixin app.yaml --load containerd \
  --containerd-namespace default --tag local/app:v1
```

Registry pushes use the configured credential helpers. Direct loads use local runtime sockets and never start a container. Each requested destination receives the same build result. A delivery failure returns a nonzero exit code and leaves earlier successful destinations intact.

## Publish and Retrieve SPDX Attestations

```bash
repo=registry.example.org/team/python
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --platform linux/amd64,linux/arm64 \
  --attest-sbom --push "$repo:v1" --sbom-path ./sboms

# Resolve the current tag for one platform.
dhio attestation sbom "$repo:v1" --platform linux/amd64 > current.spdx.json

# Retrieve the exact subject even if the tag moves.
digest=sha256:$(jq -r '.subject[0].digest.sha256' ./sboms/*linux-amd64.intoto.json)
dhio attestation sbom "$repo@$digest" > retrieved.spdx.json
```

Ordinary DHI builds embed SPDX at `/opt/docker/sbom/.spdx.json`. Adding `--attest-sbom` enables package details and wraps each platform's SPDX document in an **unsigned** in-toto statement. The inventory comes from the builder's package and download records. It can miss software installed outside those records, including language dependencies.

With `--push`, dhio publishes the statements as OCI referrers in the destination repository. With `--output-image-dir`, the layout keeps the runnable index under `latest` and includes the referrers separately. Use `--sbom-path` for standalone SPDX and statement files. Docker tarballs and runtime loads alone cannot carry these referrers. Scratch and additive Kit payloads retain their minimal filesystem.

Tags default to Linux on the host architecture. Use `--platform` to select a platform from a tag or index digest. A digest alone is used directly as the subject. Use `--referrer-repo` when a separate repository holds the attestations. Add `--anonymous` to ignore Docker credentials, or `--referrer sha256:…` to select among multiple SPDX statements. Retrieval checks the content digests and subject bindings. It does not authenticate the publisher.

For an official DHI image, use your existing Docker login.

```bash
dhio attestation sbom dhi.io/python:3.14-debian13 --platform linux/amd64 > python.spdx.json
```

`dhio` checks the image repository first. If it lacks the requested SBOM or denies access to referrers, `dhio` tries Docker Scout with the same platform digest. An explicit `--referrer-repo` disables that fallback.

## Build Sandbox Kits

```bash
examples=examples/sandbox-kit-spec
dhio build --kit "$examples/shared-cache/shared-cache.yaml" \
  --platform linux/amd64,linux/arm64 --output-image-dir ./shared-cache
dhio build --kit "$examples/motd/motd.yaml" --kit-arg greeting=there \
  --output-image-dir ./motd
dhio build --kit "$examples/hello/hello.yaml" --kit-arg greeting=there \
  --platform linux/amd64 --output-image-dir ./hello
```

Use `dhio build image.yaml --kit workload.yaml` or `dhio build --base-image REF --mixin content.yaml --kit workload.yaml` for native content. A declaration-only mixin needs only `--kit`. A set resolves published members and checks dependencies, collisions and configuration before composition. Kits use `--output-image-dir`, `--push` or `--load containerd` to preserve manifest annotations. The layout names its inner index `latest`.

To see what the Kit contains, extract the staged files to a new directory.

```bash
dhio inspect --image-dir ./hello --platform linux/amd64 --extract-kit ./hello-files
dhio inspect --base-image docker.io/sbx/claude:latest --extract-kit ./claude-files
```

Every Kit carries its expanded `kit.yaml`. A native DHI recipe or Dockerfile also supplies `kit.dockerfile`. The [catalog Claude walkthrough](SANDBOX_KITS.md#6-build-the-catalog-kit-with-dhio) shows how to use `--build-replacements` for stages that would otherwise need shell commands. Kit build arguments can read matching native DHI variables such as `VERSION`.

Sets containing only mixins remain usable as mixins in another set. Member arguments with environment destinations need concrete values or defaults. Conflicting exports fail. Grouped capability choices remain available to the runtime. When a workload declares a command, dhio checks that its executable is reachable by the image user, including through links and `PATH`. This check never starts the process.

No BuildKit frontend or sibling checkout is needed to compile or run `dhio`. The [bundled examples](examples/README.md) include both the [standalone Claude Kit](USAGE.md#59-build-the-standalone-claude-sandbox-kit) and the [DHI catalog pair](SANDBOX_KITS.md#6-build-the-catalog-kit-with-dhio).

For independent conformance testing, build upstream `cmd/kit-tck` in its own checkout and run `KIT_TCK=/path/to/kit-tck scripts/verify-kits.sh` here. Set `KIT_EXAMPLES` to override the examples directory. Set `CHECK_HELLO=1` to include the DHI workload, optionally with `HELLO_LOCK` and `DHIO_CACHE` for offline replay.

See the [CLI Usage Guide](USAGE.md) for merge rules, supported recipes and runtime endpoints.
