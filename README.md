![dhio](assets/_dhio_logo_image.png)

# dhio

## What is It?

`dhio` is like the [`apko`](https://github.com/chainguard-dev/apko) container image builder and the [`melange`](https://github.com/chainguard-dev/melange) APK package builder combined into one. It can also build [Docker Sandbox Kits](https://docs.docker.com/sandboxes/kits/author/).

`dhio` takes its name from `apko`, replacing `apk` with `dhi` for Docker Hardened Images. It builds Debian 12 and Debian 13 [DHI Catalog](https://github.com/docker-hardened-images/catalog) definitions into OCI images as a standalone CLI, without BuildKit, a daemon or root.

Use the [`dhio` IX Labs playground](https://labs.iximiuz.com/playgrounds/dhio-demo-9b13879b) to try it without installing it locally. 

Get the current version of `dhio` from the [latest release page](https://github.com/GoodDockerfiles/dhio/releases/latest).


To learn more about `dhio` you can start with a [bundled example](examples/README.md), [customize an image](#compose-and-extend-an-image), [build a package](#build-a-package) or [build a Sandbox Kit](#build-sandbox-kits).

For more Docker Hardened Image internals read the [DHI Image Guide](DHI_IMAGES.md).

## Build Your First Image

Build Python 3.14 on Debian 13 and save it as a Docker archive.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --output-tar python.tar
```

**You only need `dhio build`.** It resolves dependencies, verifies repository signatures and package hashes, and writes `python.tar`. You can skip the [optional checks](#optional-checks) and [lockfile](#save-and-reuse-a-build-plan-optional).

To import the output container image archive later, run `docker load -i python.tar`. The archive uses the recipe's image name and first tag unless you supply an explicit `--tag` flag. For other options see the examples below where the `--load` and `--push`  flags in `dhio build` are used.

See [Python 3.14 on Debian 12 and 13](USAGE.md#51-build-python-314-on-debian-12-and-debian-13) to compare the two DHI recipe formats.

## Publish and Load

Choose where `dhio build` should send the image. Each example below builds directly from the YAML. You can skip the tarball.

### Load into a Local Runtime

`--load` requires a tag and a running Docker, Podman or containerd service. It adds the image to the local store without starting a container.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --load docker --tag local/dhi-python:3.14
```

To check the result, run `docker run --rm local/dhi-python:3.14 python3 --version`. For Podman or containerd, change `--load docker` to `--load podman` or `--load containerd` in the build command.

### Push to a registry

Replace the example destination with a repository you can write to. dhio uses your configured Docker credentials.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --push registry.example.org/team/python:3.14
```

### Save an OCI image directory

Use `--output-image-dir` to keep multiple architectures together on disk. Give it a new or empty directory.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --output-image-dir ./python-image
```

### When do I need `--platform`?

`--platform` is optional. Use it to change which Linux architectures dhio builds.

| Output | Default |
|---|---|
| `--output-tar` alone | Your machine's CPU architecture, such as `linux/arm64` on Apple Silicon |
| `--load` alone | The local runtime's platform |
| `--push` or `--output-image-dir` | All platforms in the merged YAML, or `linux/amd64` if none are declared |

The Python recipe declares both `linux/amd64` and `linux/arm64`. Add `--platform linux/amd64` to build only for x86-64 servers, even on an ARM Mac. See [platform selection](USAGE.md#choosing-a-platform) for other commands.

## Compose and extend an image

Use **`--mixin FILE`** to customize an image without editing the original DHI definition. The file uses the same YAML fields as the definition and only needs to describe your changes. For example, you can keep the Python recipe up to date with Docker's catalog and maintain your application in a separate file.

### Add an application with `--mixin`

The bundled [app.yaml](examples/docker-hardened-images/python/app.yaml) adds a Python script, sets an environment variable and replaces the image's default command so the script runs when the container starts.

```yaml
environment:
  GREETING: Hello from dhio
paths:
  - type: file
    path: /app/main.py
    content: |
      import os
      print(os.environ["GREETING"])
cmd: [python3, /app/main.py]
```

Build the application image from the two files.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --mixin examples/docker-hardened-images/python/app.yaml \
  --output-tar app.tar
```

When the container starts, it prints `Hello from dhio`. To give the image its own name in Docker, add `--tag local/app:v1` to the build.

### Reuse a `dhictl customization create` file

Use **`--mixin-dhictl-customization FILE`** if you already have a customization written for Docker's `dhictl`. The bundled [changes.yaml](examples/docker-hardened-images/python/changes.yaml) adds `curl`, sets the working directory and supplies a team greeting.

```yaml
name: team-python
targets:
  - destination: my-org/dhi-python
    tag_definition_id: python/debian-13/3.14
platforms: [linux/amd64, linux/arm64]
contents:
  packages: [curl]
working-directory: /app
environment:
  GREETING: Hello from the team
```

dhio translates `working-directory` to the DHI field `work-dir` locally. It ignores the remote `targets` and uses the image you specify on the command line. You can run this example as written without creating a Docker Hub organization or submitting anything to Docker's customization service.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --mixin-dhictl-customization examples/docker-hardened-images/python/changes.yaml \
  --output-tar team-python.tar
```

### Combine both files

dhio applies mixins **from left to right**. Here `changes.yaml` sets `GREETING` last, so the script prints `Hello from the team`.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --mixin examples/docker-hardened-images/python/app.yaml \
  --mixin-dhictl-customization examples/docker-hardened-images/python/changes.yaml \
  --output-tar team-app.tar
```

Swap the two mixin lines and the script prints `Hello from dhio`. Both orders keep `curl` and `/app/main.py`. Package and file lists are appended. Environment variables merge by name. A later `cmd` or `entrypoint` replaces the entire command list.

### Apply a mixin to a prebuilt image

Use `--base-image` to start with a published Python image. dhio keeps its existing layers, OS identity and runtime settings except where the mixin changes them.

```bash
dhio build --base-image dhi.io/python:3.14-debian13 \
  --mixin examples/docker-hardened-images/python/app.yaml \
  --output-tar prebuilt-app.tar
```

Adding packages to a prebuilt image requires a supported Debian 13 base with a dpkg database. For upgrades, removals or account changes, start from the DHI definition. See [prebuilt image restrictions](USAGE.md#composing-and-auditing-inputs).

## Build a package

Use `dhio package build` when you want to reuse the same software in several images. The [greeting recipe](examples/greeting-package.yaml) packages a text file for AMD64 and ARM64. It needs no network or container runtime. Choose a new output directory.

```bash
dhio package build examples/greeting-package.yaml --output-dir ./greeting
```

The directory contains Debian packages and an OCI filesystem artifact. To install the Debian package into the Python image, use `--package-dir` to tell dhio where to find it and `--package-append` to request it by name.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --package-dir ./greeting --package-append dhio-greeting \
  --output-tar greeting.tar
```

The image now contains `/usr/share/dhio/greeting.txt`. You can also list `dhio-greeting` in the image YAML under `contents.packages` and omit `--package-append`.

Recipes that compile software run their build commands in a Docker or Podman container. See the [Package Build Guide](DHI_PACKAGES.md) and the [Claude clipboard bridge example](SANDBOX_KITS.md#build-the-clipboard-bridge-from-source).

## Build Sandbox Kits

Pass a Sandbox Kit v3 descriptor with `--kit`. Use `--output-image-dir`, `--push` or `--load containerd` to preserve the Kit metadata. Docker tarballs lose the annotations the sandbox runtime needs.

### Build a workload

The [Hello workload](examples/sandbox-kit-spec/hello/) uses its companion Dockerfile to select a DHI template and set the greeting. dhio reads the supported instructions directly. The first build needs access to the template image.

```bash
dhio build --kit examples/sandbox-kit-spec/hello/hello.yaml \
  --output-image-dir ./hello
```

For a larger workload, try [Claude on a prebuilt template](USAGE.md#59-build-the-standalone-claude-sandbox-kit) or [Claude from its DHI image and Kit definitions](SANDBOX_KITS.md#6-build-the-catalog-kit-with-dhio).

### Build a mixin Kit

A Sandbox Kit mixin is a separate image that the sandbox runtime can combine with a workload. Build it with `--kit`. The [Shared Cache Kit](examples/sandbox-kit-spec/shared-cache/shared-cache.yaml) lets sandboxes share a pip cache.

```bash
dhio build --kit examples/sandbox-kit-spec/shared-cache/shared-cache.yaml \
  --output-image-dir ./shared-cache
```

The [MOTD Kit](examples/sandbox-kit-spec/motd/motd.yaml) adds `/etc/motd`. Here the optional `--kit-arg` changes its message from `hello world` to `hello there`.

```bash
dhio build --kit examples/sandbox-kit-spec/motd/motd.yaml \
  --kit-arg greeting=there --output-image-dir ./motd
```

These three examples default to `linux/amd64`. Add `--platform linux/amd64,linux/arm64` to build both architectures. For changes applied at build time, see [`--mixin`](#compose-and-extend-an-image).

### Read a published Kit's declarations

Use `inspect --extract-kit` to copy the declarations into a new directory without rebuilding the Kit.

```bash
dhio inspect --base-image docker.io/sbx/claude:latest --extract-kit ./claude-files
```

`kit.yaml` contains the expanded descriptor. When a build recipe is present, `kit.dockerfile` contains that recipe, which can be DHI YAML or Dockerfile instructions. See [inspecting local and published Kits](USAGE.md#kit-files-in-the-image).

## Publish and retrieve SPDX attestations

### Download an existing SBOM

To save the software bill of materials (SBOM) for an official DHI image, use your existing Docker login. This reads the published SPDX document without downloading image layers.

```bash
dhio attestation sbom dhi.io/python:3.14-debian13 > python.spdx.json
```

For a tag, dhio selects Linux on your machine's architecture. It checks the image repository first and tries Docker Scout if the DHI repository lacks the SBOM or denies access to referrers.

### Publish an SBOM with your image

Add `--attest-sbom` to a registry push to publish an **unsigned** in-toto statement for each platform. Replace the example repository with your own.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --push registry.example.org/team/python:3.14 --attest-sbom
```

The SBOM covers packages and downloads recorded by dhio. It can miss language dependencies. See the [SBOM guide](USAGE.md#retrieve-a-published-sbom) for local copies, digest lookups and verification limits.

## Optional checks

`dhio build` merges the YAML and resolves dependencies itself. Run these checks only when you want to see the inputs or investigate a problem.

**Preview the merged YAML.** `inspect --merged` reads local files without fetching packages. Look for the `GREETING` variable and the new startup command.

```bash
dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --mixin examples/docker-hardened-images/python/app.yaml --merged
```

**Check package versions.** `resolve` reads repository indexes and lists the packages it would select for the first platform in the definition. This example shows which repository supplies `curl`.

```bash
dhio resolve examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --package-append curl
```

**Check an existing image.** `inspect --inventory` downloads the image if needed and reports its OS, installed packages, file owners and Kit metadata as JSON.

```bash
dhio inspect --base-image dhi.io/python:3.14-debian13 --inventory
```

## Save and reuse a build plan (optional)

An ordinary build needs no lockfile. To reuse the same package versions and image digests later, add `--write-lockfile` when you build.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --write-lockfile python.lock.json --output-tar original.tar
```

On a later build, `--lockfile` reads the saved plan. Use the same input files and a platform recorded in the plan.

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --lockfile python.lock.json --output-tar replay.tar
```

To prevent downloads, add `--offline` to the second command and keep the populated cache. See [lockfiles and offline builds](USAGE.md#33-dhio-lock) for preparing a plan without keeping an image.
