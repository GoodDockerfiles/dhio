# Building DHI Packages With `dhio package build`

Use `dhio package build` to prepare files or compile software once, then reuse the result in one or more `dhio build` image definitions. The package recipe owns the build commands and toolchain. The image definition chooses which packages or files to install. This is the same division of work as building a package with Melange and assembling an image with apko.

**Where do commands run?** If the recipe only declares files, dhio assembles the package in Go on the host. If it contains `contents.builds`, you must select `--runner docker` or `--runner podman`. Each stage runs in a fresh Linux container for each target platform. Recipe shell commands run inside that container. Neither path uses BuildKit. A later `dhio build` reads the finished package and never starts the package worker.

| What you want in the final image | Package format | Image recipe | Result |
|---|---|---|---|
| A package with Debian ownership records and runtime dependencies | `--format deb` | `contents.packages` | dhio resolves dependencies, installs the archive and records it in the dpkg database. |
| Specific files, such as a helper binary and its SBOM | `--format oci` | `contents.artifacts` | dhio selects the platform and copies the requested paths. There is no dpkg registration or automatic dependency resolution for those files. |
| Both options available to image authors | `--format both` (default) | Choose one method per package | Both formats come from the same per-platform build. |

The output is a **local directory**. The command does not push to a registry, load a runtime image, sign packages or create an APT repository. A `package://` reference is resolved through `--package-dir`. It is local to dhio.

If you're starting with a DHI image declaration, see [Handling existing image build stages](#handling-existing-image-build-stages).

## Try both installation methods offline

Run the examples from the dhio repository root in one shell. They use `dhio` and `jq`. The greeting example requires no container runtime, package repositories or network access.

### 1. Build a package

[examples/greeting-package.yaml](examples/greeting-package.yaml) is a complete recipe.

```yaml
package:
  name: dhio-greeting
  version: "1.0.0-1"
  maintainer: Example Maintainer <maintainer@example.org>
  description: A small file for testing local package installation
platforms: [linux/amd64, linux/arm64]
paths:
  - type: file
    path: /usr/share/dhio/greeting.txt
    mode: "0644"
    content: |
      Hello from dhio ${VERSION} on ${target.arch}.
```

```bash
work=$(mktemp -d)
echo "$work"
dhio package build examples/greeting-package.yaml \
  --offline --output-dir "$work/greeting" > "$work/result.json"

jq '.platforms | keys' "$work/result.json"
ls "$work/greeting"
```

The two packages contain different greetings. For example, the arm64 file reads `Hello from dhio 1.0.0-1 on arm64.` The CLI writes the index to stdout as JSON and saves a formatted copy in `packages.json`. Progress and worker logs go to stderr.

### 2. Install the Debian package and verify ownership

```bash
cat > "$work/image.yaml" <<'YAML'
image: local/greeting
platforms: [linux/amd64, linux/arm64]
contents:
  packages: [dhio-greeting=1.0.0-1]
YAML

dhio build "$work/image.yaml" --package-dir "$work/greeting" \
  --offline --debian-fallback=false --cache-dir "$work/cache" \
  --write-lockfile "$work/image.lock" --output-image-dir "$work/image"

dhio inspect --image-dir "$work/image" --platform linux/amd64 \
  --inventory | jq '.owners["/usr/share/dhio/greeting.txt"]'
```

The owner should be `dhio-greeting`. Supplying `--package-dir` makes the package available. The entry under `contents.packages` requests installation. This example disables implicit Debian repositories because the package has no dependencies. Explicitly declared repositories remain active.

### 3. Replay the image lock

```bash
dhio build "$work/image.yaml" --package-dir "$work/greeting" \
  --offline --debian-fallback=false --cache-dir "$work/cache" \
  --lockfile "$work/image.lock" --output-image-dir "$work/replay"
diff -rq "$work/image" "$work/replay"
```

With unchanged inputs and timestamps, `diff` should print nothing. Keep the package directory alongside the lock. The lock records digests and carries no package bytes.

### 4. Import the file from OCI instead

Read `artifact` from the same package index. The unquoted heredoc expands `$ref` so the generated YAML contains a literal digest-pinned reference.

```bash
ref=$(jq -er '.artifact' "$work/greeting/packages.json")
cat > "$work/files.yaml" <<YAML
image: local/greeting-files
platforms: [linux/amd64, linux/arm64]
contents:
  artifacts:
    - name: "$ref"
      includes:
        - usr/share/dhio/greeting.txt
        - opt/docker/sbom/dhio-greeting/**
YAML

dhio build "$work/files.yaml" --package-dir "$work/greeting" \
  --offline --debian-fallback=false --cache-dir "$work/cache" \
  --output-image-dir "$work/files"
```

The greeting and its package SBOM are now part of the image filesystem. The image receives only the selected paths. Include any required shared libraries separately. Both demonstration images are filesystem examples without an application entrypoint.

## Handling existing image build stages

### 1. Decide which stages need a package

**You don't have to turn every image `contents.builds` entry into a package.** The same YAML key has different roles in an image definition and a package recipe. `dhio build` can translate some image stages into filesystem operations. It never extracts a package recipe or runs an image stage's shell commands. `dhio package build` executes supported pipelines from a separate package recipe.

| What the image stage does | How to handle it today |
|---|---|
| Exports literal files, directories or symlinks declared in `paths` | Leave the stage in place if dhio can derive its `outputs` entirely from those paths. The translator accepts an empty pipeline or just the recognized shell setup line `set -eux -o pipefail`. |
| Downloads a prebuilt binary | Replace the stage with a checksummed `contents.files` entry. Use `paths` for directories and links. |
| Generates a glibc loader cache | Use the native `ld-so-cache` replacement. |
| Compiles software or runs a script | To build from source with dhio, adapt the commands, inputs, worker and exported files into a package recipe. If a suitable artifact already exists, you can import its files directly. |
| Uses catalog actions such as `dpkg/source`, `dpkg/patch` or `dpkg/build` | These actions are unsupported in package recipes too. Copying the stage verbatim will fail. Supply a prebuilt result or adapt the process to supported steps. |

Any remaining unsupported stages block a complete build. Adding a package to the image or passing `--package-dir` alone leaves the original stage in place. Remove it from your copy of the image YAML or replace it by name. For an ordinary image, `--skip-builds` omits unresolved outputs and produces a partial image. Sandbox Kits require all stages to be accounted for.

### 2. Install a Debian package in an edited image definition

Use this approach for dpkg ownership tracking and dependency resolution. Build the [clipboard bridge package](examples/docker-hardened-images/claude/clipboard-bridge.yaml) from the repository root.

```bash
dhio package build examples/docker-hardened-images/claude/clipboard-bridge.yaml \
  --runner docker --format deb --output-dir ./bridge-deb
```

In your copy of the image YAML, remove the `clipboard-bridge` entry from `contents.builds`. Append the package to the existing top-level `contents.packages` list. Keep other packages and handle any remaining stages separately. The following minimal image shows the resulting package request in isolation.

```yaml
image: local/bridge
platforms: [linux/amd64, linux/arm64]
contents:
  packages:
    - clipboard-bridge=0.3.1-1
```

Save this example as `bridge-image.yaml` and build it with the local package directory.

```bash
dhio build bridge-image.yaml --package-dir ./bridge-deb \
  --debian-fallback=false --offline --output-image-dir ./bridge-image
```

The bridge has no declared runtime dependencies. For an image that also needs upstream packages, keep the necessary repositories enabled and allow downloads unless the inputs are cached.

### 3. Keep the original image YAML and replace a stage with OCI files

Use this approach when tracking an upstream catalog file unchanged. A separate `--build-replacements` file replaces named stages in memory. Its `contents` accepts `files` and `artifacts`. It currently cannot add `packages` directly.

```bash
claude=examples/docker-hardened-images/claude
dhio package build "$claude/clipboard-bridge.yaml" \
  --runner docker --format oci --output-dir ./bridge-oci

ref=$(jq -er '.artifact' ./bridge-oci/packages.json)
sed "s|docker.io/sbx/claude@sha256:[a-f0-9]*|$ref|" \
  "$claude/claude-builds.yaml" > bridge-replacements.yaml

dhio build "$claude/claude-dev.image.yaml" --kit "$claude/claude-dev.kit.yaml" \
  --package-dir ./bridge-oci --build-replacements bridge-replacements.yaml \
  --output-image-dir ./claude-local-kit
```

The generated replacement file changes only the source of the clipboard bridge. The `includes` list selects `usr/local/bin/clipboard-bridge` and `opt/docker/sbom/clipboard-bridge/**` from the pinned local OCI index. dhio imports these files without registering a Debian package. The remaining replacements still handle the Claude executable and glibc cache.

### 4. Apply the choice to the Claude Sandbox Kit

The Claude Code 2.1.351 catalog recipe has five stages. Only the clipboard bridge needs a separate package build if you want to compile the helper yourself.

| Stage | How the Claude example handles it |
|---|---|
| Two `filesystem` stages | Leave both in the image YAML. dhio translates them automatically. |
| `install-claude-code` | Download the verified executable for the target platform, set ownership and create the symlink. |
| `clipboard-bridge` | The checked-in replacement imports the binary and SPDX files from a pinned Docker image. To build from source, substitute the local `package://` reference for that image reference. |
| `ld.so.cache` | Generate the cache from the assembled image's libraries. |

Start with [all three Claude replacements](examples/docker-hardened-images/claude/claude-builds.yaml). Follow the [Claude walkthrough](SANDBOX_KITS.md#build-the-clipboard-bridge-from-source) to generate the local replacement file and build with the original image and Kit YAML files. If you choose the Debian approach instead, remove the bridge stage from your image copy and omit its replacement while retaining the other two.

## Command reference

```text
dhio package build RECIPE.yaml --output-dir DIR [options]
```

| Option | Behavior |
|---|---|
| `--output-dir DIR` | Required. Choose a new path, even if an existing directory is empty. dhio creates missing parents and publishes the directory after all targets succeed. |
| `--format deb\|oci\|both` | Defaults to `both`. All formats include an index, SPDX files and provenance. |
| `--platform OS/ARCH` | Repeat or use a comma-separated list. Supports `linux/amd64` and `linux/arm64` without variants. Defaults to the recipe's `platforms`, or `linux/amd64` if both are omitted. If the recipe declares targets, the flag can select a subset. |
| `--runner docker` or `--runner podman` | Required for pipelines. The selected CLI must be on PATH and have access to a working Linux container runtime. |
| `--cache-dir DIR` | Stores verified downloads. Defaults to the `dhio` directory in the user cache. The runtime manages worker images separately. |
| `--offline` | Requires local copies of all downloads and any worker image. The default permits host downloads and pulling a missing worker. Worker networking is always disabled. |
| `--source-date-epoch SECONDS` | Nonnegative Unix timestamp for generated artifacts and the worker environment. Takes precedence over `SOURCE_DATE_EPOCH`. Defaults to zero when neither is set. |

To build a single Debian archive, use a fresh directory.

```bash
dhio package build examples/greeting-package.yaml --offline \
  --platform linux/arm64 --format deb --output-dir "$work/arm64"
```

## Writing a package recipe

Use a single YAML document. dhio supports a subset of Docker Hardened Images (DHI) recipe syntax. Catalog package recipes that use `dpkg/source`, `dpkg/patch` or `dpkg/build` need adaptation. An unsupported `uses` action fails validation.

| Field | What to supply |
|---|---|
| `package.name` | Required. At least two characters, starting with a lowercase letter or digit. Additional characters may include `+`, `.` and `-`. |
| `package.version` | Required. Quote the version, for example `"1.0.0-1"`. Start with a digit after any numeric epoch. |
| `package.maintainer`, `package.description` | Required nonempty single lines. |
| `package.license` | Optional SPDX license expression recorded in the SBOM. |
| `package.depends` | Runtime requirements for the Debian package, for example `["libc6 (>= 2.36)", "ca-certificates"]`. Supported operators are `=`, `>=`, `<=`, `<<` and `>>`. Alternatives and multiarch qualifiers are unsupported. Supply build tools in the worker image. |
| `platforms`, `vars` | Target list and variables for file and path expansion. `package.version` supplies `${VERSION}`. Any explicit `vars.VERSION` must match. |
| `paths`, `symlinks` | Final filesystem entries. A `type: file` can use inline `content` or a `source` relative to the recipe directory. For symlinks, `source` is the link target. |
| `contents.files` | Downloads placed in the final package. Specify `url`, `checksum` with `sha256:` or `sha512:`, and an absolute `path`. A trailing slash or `includes` / `excludes` requests archive extraction. |
| `worker`, `contents.builds` | Declare the execution environment and stages together when a build requires commands. |

Use absolute destination paths and quoted octal modes. A package must contain at least one regular file or symlink per target. dhio rejects deletion entries, special permission bits, invalid parent directories and ELF binaries for the wrong architecture.

## Compiling software in a worker

The [clipboard bridge recipe](examples/docker-hardened-images/claude/clipboard-bridge.yaml) builds the helper used by the Claude Sandbox Kit. It pins the source commit, the Go module inputs and the worker image. From the repository root, with Docker running, use a new destination for each build.

```bash
dhio package build examples/docker-hardened-images/claude/clipboard-bridge.yaml \
  --runner docker --output-dir ./bridge

# Repeat using the cached downloads and local worker image.
dhio package build examples/docker-hardened-images/claude/clipboard-bridge.yaml \
  --runner docker --offline --output-dir ./bridge-offline
```

Use `--runner podman` to select Podman. The selected runtime must be able to run the declared worker platform, using emulation if needed. The example runs a `linux/amd64` worker twice, once for each target. Both runs test on amd64. The second run cross-compiles the executable for arm64. Testing the resulting arm64 binary requires a separate run on a compatible system.

### How the stage runs

1. **Prepare inputs on the host.** dhio verifies the checksums of stage `contents.files`, reads stage `paths` and streams files and directories under `/work` to the worker as a tar archive. Top-level files go directly into the package. Use stage inputs for source code that should stay out of the package.
2. **Start the container.** Go invokes the selected `docker run` or `podman run` executable. `worker.image` must be a fully qualified image reference pinned by SHA-256 digest. `worker.platform` must be `linux/amd64` or `linux/arm64`. The image needs `/bin/sh`, GNU-compatible `tar` and the tools used by the pipeline.
3. **Execute the pipeline.** Each stage needs a unique `name`, a nonempty `pipeline` and `outputs`. The working directory defaults to `/work`. Each step runs in a new `/bin/sh -eu -c` shell with stdin closed to input and logs sent to stderr. Files persist between steps within a stage. A `cd` or `export` in one step does not affect the next. Stages have separate filesystems.
4. **Collect outputs.** The worker returns a tar stream on stdout. dhio accepts only declared regular files, up to 512 MiB combined per stage. Each `source` must be under `/work` and each `target` must be an absolute package path. Set `mode: "0755"` for executables. The defaults are `0644` and UID/GID `0:0`.
5. **Package on the host.** dhio validates the combined payload and writes the requested formats. Only explicitly mapped worker outputs enter the package. The compiler, source tree and caches remain in the disposable container.

The following excerpt from [the full recipe](examples/docker-hardened-images/claude/clipboard-bridge.yaml) shows the steps after dhio stages the source archive and the local Go module proxy. Here `work-dir` is `/work/src`.

```yaml
pipeline:
  - name: unpack source
    runs: tar -xzf /work/bridge.tar.gz --strip-components=1
  - uses: go/hermetic@v1
  - name: unit tests on the worker platform
    runs: go test -mod=readonly ./...
  - uses: go/build@v1
    with:
      packages: ./cmd/clipboard-bridge
      ldflags: ["-s -w", "-X main.version=v0.3.1"]
      output: /work/out/clipboard-bridge
outputs:
  - source: /work/out/clipboard-bridge
    target: /usr/local/bin/clipboard-bridge
    mode: "0755"
    uid: 0
    gid: 0
```

### Supported steps and environment

| Step | Behavior inside the worker |
|---|---|
| `runs` | Execute the supplied shell script. Use `$TARGETARCH`, `$TARGETOS`, `$VERSION` and `$SOURCE_DATE_EPOCH` for the selected target, package version and timestamp. |
| `go/bump@v3` | Run `go mod edit -require` for each `module@version` in `with.deps`. Set `with.tidy: true` to run `go mod tidy`. |
| `go/hermetic@v1` | Run `go mod download` and `go mod verify` against the staged local module proxy. |
| `go/build@v1` | Compile a single relative package from `with.packages` to `with.output` under `/work`. Sets `GOOS=linux` and `GOARCH=$TARGETARCH` and uses `-mod=readonly -trimpath -buildvcs=false`. Optional `with.ldflags` entries are joined with spaces. |

The worker exports `HOME=/work/home`, `TMPDIR=/work/tmp`, `GOPATH=/work/gopath` and `GOCACHE=/work/gocache`. It sets `CGO_ENABLED=0`, `GOTOOLCHAIN=local`, `GOPROXY=file:///work/proxy` and `GOSUMDB=off`. The bridge recipe stages checksummed `.info`, `.mod` and `.zip` files under `/work/proxy`. When adding a dependency, include the module files needed by tests as well as compilation.

### Container settings and network access

| Setting | Value |
|---|---|
| Network and mounts | `--network=none`, read-only root filesystem, no host bind mounts or daemon socket passed into the worker |
| Writable build area | `/work` on a 1 GiB tmpfs with `exec,nosuid,nodev,mode=1777` |
| User and privileges | UID/GID `65534:65534`, all Linux capabilities dropped, `no-new-privileges` |
| Resource limits | 2 CPUs, 2 GiB memory and 256 processes |
| Image and cleanup | `--pull=missing` by default, `--pull=never` offline, `--rm` on exit |

Review worker images and commands before running them. The host can fetch inputs and the runtime can pull the worker image before the isolated steps start. A network request inside `runs` will fail even without `--offline`. To prepare for disconnected builds, run once with network access, then reuse the same download cache and runtime image store.

For the Claude image, the [local bridge walkthrough](SANDBOX_KITS.md#build-the-clipboard-bridge-from-source) shows how to substitute the new `package://` reference in the build replacements. The helper and its SBOM are copied into the image at build time. No Sandbox Kit runtime mixin is involved.

## Output files and verification

A default build of the greeting recipe produces this directory.

```text
greeting/
  packages.json
  dhio-greeting_1.0.0-1_amd64.deb
  dhio-greeting_1.0.0-1_amd64.spdx.json
  dhio-greeting_1.0.0-1_amd64.provenance.json
  dhio-greeting_1.0.0-1_arm64.deb
  dhio-greeting_1.0.0-1_arm64.spdx.json
  dhio-greeting_1.0.0-1_arm64.provenance.json
  oci/
    oci-layout
    index.json
    blobs/sha256/
```

- **`packages.json`** contains schema version 1, package metadata, the raw recipe's SHA-256, relative filenames and checksums by platform. For OCI, `artifact` pins the digest of `oci/index.json`. Each platform's `manifest` pins its own image manifest. Use the full `artifact` value in image YAML.
- **`.deb`** contains Debian control metadata and the payload. dhio writes the archive in Go without invoking `dpkg-deb`. Generated packages have no maintainer scripts.
- **`oci/`** is a multi-platform OCI image layout carrying the package filesystem. Each platform includes an additional copy of the package SBOM at `/opt/docker/sbom/<name>/.spdx.<name>.json`. Reserve that path for dhio.
- **`.spdx.json`** is an SPDX 2.3 inventory of the package's regular files with SHA-1 and SHA-256 checksums. Its scope excludes the worker toolchain and a full dependency or vulnerability analysis.
- **`.provenance.json`** is an unsigned in-toto Statement v1. Its subjects cover the SPDX file and whichever Debian archive and OCI platform manifest were produced. Its dhio-specific predicate records the builder version, recipe digest, platform, worker, runner, input materials and timestamp.

Inspect the greeting package metadata with the same `$work` from the offline example.

```bash
jq '.platforms["linux/amd64"]' "$work/greeting/packages.json"
jq '.files[].fileName' "$work/greeting/dhio-greeting_1.0.0-1_amd64.spdx.json"
jq '{subject, predicate}' "$work/greeting/dhio-greeting_1.0.0-1_amd64.provenance.json"
```

### Resolution and trust

Use `--package-dir` with `resolve`, `lock` and `build`. Point it at the directory containing `packages.json`. Repeat it for different package names. Each supplied directory must have an output for each requested image platform.

For Debian packages, the resolver normally chooses the highest eligible version and favors local packages on equal versions. Use `--prefer-declared` to prioritize local packages over configured repositories. Request an exact version when the version matters. Keep the relevant repositories available for runtime dependencies.

Only use directories from trusted producers. dhio checks recorded hashes and package metadata. An attacker able to replace the unsigned index can also replace the hashes. An independently trusted image lock pins the package index and selected inputs. Retain the entire output directory for replay, including the SPDX and provenance files. A fixed timestamp helps reproducibility, but build commands can still generate varying bytes.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Output already exists | Choose a new `--output-dir` for each build. |
| Pipeline requires an explicit runner | Pass `--runner docker` or `--runner podman` and verify the client can start the pinned Linux image. |
| Download or worker unavailable offline | Populate the download cache and the selected runtime's image store. Check `--cache-dir` and `worker.platform`. |
| Go cannot find a module | Check the exact module version and proxy paths under `/work/proxy`. Adding network access to the host alone cannot fix missing worker inputs. |
| Missing output or wrong ELF architecture | Check `with.output` against `outputs[].source`. For custom `runs` commands, configure the compiler for `$TARGETARCH`. |
| Package missing from the image | Check `--package-dir`, target platform, requested version and format. A Debian request requires a `.deb`. An artifact request requires the OCI output. |
| Digest or lock mismatch | Restore the original complete package directory. For an intentional change, update the artifact reference if applicable and regenerate the image lock after reviewing the new inputs. |
