# How Docker built the Claude Sandbox Kit

**The published `sbx/claude` workload combines a DHI image definition and a Sandbox Kit descriptor.** The image definition supplies the filesystem and process configuration. The Kit descriptor supplies the sandbox arguments, capabilities and rules for discovering software. The separate Claude example in `docker/sandbox-kit-spec` demonstrates another way to build a workload. See the official docs about [`Kits`](https://github.com/docker/sandbox-kit-spec/blob/main/docs/kit-intro.md) and how to [`build`](https://github.com/docker/sandbox-kit-spec/blob/main/docs/building-kits.md) for general Sandbox Kit background.

This guide shows how the Claude Code Sandbox Kit is built (**2.1.351**). At the time of inspection, [`sbx/claude:latest` on Docker Hub](https://hub.docker.com/r/sbx/claude) resolved to the same multi-platform index as the [Sandbox Kit specification linked on Docker Hub](https://hub.docker.com/layers/sbx/claude/latest/images/sha256:6991b895f412f5cdbbf061f996a85739d264b02dcc2dab6715fa3819d0810e2f/sbx-kit-spec). The tag can move. The digests below identify the exact objects examined.

## 1. Which of the three declarations was used?

| Declaration | Role in the published build |
|---|---|
| [`claude-dev.image.yaml`](examples/docker-hardened-images/claude/claude-dev.image.yaml) | **Image recipe.** The build provenance identifies a generated version of this definition as the frontend input. It controls package installation, Claude Code installation, filesystem content, accounts, OS identity and process settings. |
| [`claude-dev.kit.yaml`](examples/docker-hardened-images/claude/claude-dev.kit.yaml) | **Production Kit descriptor.** All 11 capabilities and the complete argument definitions match the published workload. The builder expands the descriptor using information from the image build. |
| [`claude.yaml`](examples/sandbox-kit-spec/claude/claude.yaml) | **Standalone example.** It uses the `docker/sandbox-kit:3` frontend and a [companion Dockerfile](examples/sandbox-kit-spec/claude/claude.dockerfile). Its arguments, capabilities and installation path differ from the published build. |

The [example sources](examples/README.md) record the upstream revisions. The local catalog files are byte-identical to the pair used in this comparison. The [standalone build](USAGE.md#59-build-the-standalone-claude-sandbox-kit) uses its own template and scripts. Docker's published provenance names a separate `docker-hardened-images/definitions` repository and revision. The public catalog commit is a comparison point, not a claim about the Git checkout used by the builder.

## 2. Production build flow

```text
image/claude/debian-13/claude-dev.yaml
                  |
            dhi def merge
                  |
                  v
.build/image/claude/debian-13/claude-dev.yaml
                  |
                  v
        dhi/build:2-debian13  <----  kit/claude/debian-13/claude-dev.yaml
                  |
                  +-- Build the Debian filesystem and install Claude Code
                  +-- Set image configuration, labels and OS identity
                  +-- Resolve the Kit version and discover provided software
                  +-- Stage the build definition and expanded Kit descriptor
                  +-- Publish Kit annotations on both manifests and the index
                  |
                  v
          sbx/claude:latest
          Claude Code 2.1.351
```

The diagram shows the roles of the inputs. The SLSA build record identifies the generated image YAML and the `dhi/build:2-debian13` frontend. The staged Kit comments and descriptor comparison establish the link to the production Kit declaration. The available evidence does not show whether the frontend discovers that declaration by convention or receives it from another build service.

The image recipe declares a squashed output and five pipelines covering Claude installation, two filesystem stages, the clipboard bridge and the dynamic loader cache. The example starts from `dhi.io/sbx-templates:claude-code-docker` and installs the requested Claude release through its Dockerfile. The published image identifies `dhi.io/debian-base:trixie` as its sandbox base.

## 3. Published OCI objects

| Object | Digest |
|---|---|
| Multi-platform index | `sha256:6991b895f412f5cdbbf061f996a85739d264b02dcc2dab6715fa3819d0810e2f` |
| `linux/amd64` manifest | `sha256:e347b2eddfe23de559bb9433c603f06a38623036b59a2154279f5b8ed45a6d9f` |
| `linux/arm64` manifest | `sha256:10adfcc88d7a4336a2b74e66fa067712c38f42de02c46da7863a2d307b665ee3` |
| `linux/amd64` SLSA v1 provenance referrer | `sha256:5fcf200f39065d87ca19d6435144b5670b9658d3642b05d47997bab08022741c` |

Both platform manifests identify the same image definition and carry the same Kit descriptor as the index. Each has two compressed layers. The amd64 filesystem layer is 374,413,387 bytes and its metadata layer is 28,541 bytes. The small layer alone was sufficient to inspect the staged source files.

### Selected index annotations

| Annotation | Observed value |
|---|---|
| `com.docker.dhi.definition` | `image/claude/debian-13/claude-dev` |
| `com.docker.dhi.version` | `2.1.351` |
| `com.docker.dhi.distro` | `debian-13` |
| `com.docker.dhi.flavor` | `docker` |
| `com.docker.dhi.variant` | `dev` |
| `com.docker.dash.kit` | `claude` |
| `com.docker.sandboxes.base` | `dhi.io/debian-base:trixie` |
| `vnd.docker.sandbox.kit.schema-version` | `3` |
| `vnd.docker.sandbox.kit.descriptor` | Expanded workload descriptor with 446 `provides` entries and 11 capabilities |
| `org.opencontainers.image.source` | [`https://github.com/docker-hardened-images/definitions`](https://github.com/docker-hardened-images/definitions) |
| `org.opencontainers.image.revision` | `38792fc12b5d1bfd61a8b25077a233c8ab958a75` |

The `vnd.docker.sandbox.kit.built-by` annotation records the builder independently of the image source revision.

```json
{
  "name": "dhi/build",
  "version": "v0.0.0-20261209000609-6be0d5e31fd1+dirty",
  "revision": "6be0d5e31fd167d77e00b88095f24449dc4494fc"
}
```

The amd64 image config sets `User` to `1000`, `Entrypoint` to `["claude"]` and `Cmd` to `["--dangerously-skip-permissions"]`. The example places the option in its entrypoint. That distinction matters when the caller replaces the default command arguments.

## 4. The two files staged inside the image

The final amd64 layer contains these files.

```text
/usr/share/sandbox/kit/claude/
├── kit.dockerfile    80,327 bytes
└── kit.yaml          37,778 bytes
```

### `kit.dockerfile` contains the effective DHI YAML

The filename can be misleading. The file opens with a DHI syntax directive and a record of the command that generated the definition.

```yaml
# syntax=dhi/build:2-debian13

# DO NOT EDIT THIS FILE MANUALLY
# generated with 'dhi def merge image/claude/debian-13/claude-dev.yaml'
```

The amd64 SLSA v1 statement names the same platform manifest as its subject. Its build request records `.build/image/claude/debian-13/claude-dev.yaml` in `label:com.docker.image.source.entrypoint`. The request's `source` and `cmdline` both select `dhi/build:2-debian13`.

The base64-decoded source from `predicate.runDetails.metadata.buildkit_metadata.source.infos[0].data` was **byte-for-byte identical** to the staged `kit.dockerfile`.

Comparing the parsed effective definition with the [public image recipe for 2.1.351](https://github.com/docker-hardened-images/catalog/blob/fb03460f8973a4a0c0a9eefd4215355b6f7083ce/image/claude/debian-13/claude-dev.yaml) revealed two differences.

1. The effective `image` value is `dhi/claude`. The public value is `dhi.io/claude`.
2. The effective definition contains a `tests` section absent from the public recipe.

All other parsed top-level fields matched. The syntax comments also differ in their registry spelling. Comments do not appear in the parsed YAML comparison.

### `kit.yaml` contains the expanded workload descriptor

The file's opening comments identify the companion image definition, explain that the DHI frontend fills in version, author, source and Debian package provides, and refer to the example in `docker/sandbox-kit-spec`.

**The parsed staged YAML matched the JSON in `vnd.docker.sandbox.kit.descriptor` exactly.** This is the expanded specification displayed for the published workload. The authored Kit YAML contains build-time inputs such as `providesFrom`, which the builder resolves into concrete `provides` entries.

These comparisons establish content equality for the inspected objects. This investigation did not independently verify the publisher's cryptographic signatures.

### What the Kit advertises

The v3 [Kit-to-Kit compatibility rules](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/SPEC-v3.md#5-provides-requires-integrates-conflicts) use `provides` to check other Kits' requirements. The catalog declares `claude@${{ kit.args.version }}`. In the pinned build that becomes `claude@2.1.351`. It advertises a version without installing anything.

`providesFrom` maps an authored name to a file. For `bash: /usr/bin/bash`, the publisher reads the installed package database, locates the owner and derives `bash@5.2.37`. It does not execute the program. The expanded `kit.yaml` keeps the resulting `provides` entries and omits `providesFrom`. Installed distribution packages also contribute their own namespaced entries independently.

A single v3 declaration can carry an inline Dockerfile under `build`. Reproducing the workload that way still requires a recipe or a suitable prebuilt filesystem. The catalog descriptor alone supplies neither. dhio's bounded Dockerfile importer rejects arbitrary `RUN` commands. A v3 set can also reference an already published workload.

An OCI package and a Kit mixin can both distribute files as layers. The package supplies files during image assembly. A Kit mixin can add layers, environment settings and requests for host capabilities when the sandbox is assembled, usually before the workload starts. A published set can precompose those layers. Some mixins supply only metadata.

## 5. Comparing the two authored Kit descriptors

| Property | Sandbox Kit example | DHI catalog Kit | Published `sbx/claude` |
|---|---|---|---|
| Schema and kind | v3 workload | v3 workload | v3 workload |
| Version argument destination | `CLAUDE_VERSION` | `VERSION` | `VERSION` |
| Version input | Defaults to `2.1.316` | Required | Required argument retained, version resolved to `2.1.351` |
| Capabilities | 9 | 11 | 11 |
| Agent session contract | `agent-sessions@2` | `agent-sessions@1` | `agent-sessions@1` |
| SSH agent | Absent | Present | Present |
| Open URL | Absent | Present | Present |
| Discovery | `providesCommands: true` | 29 `providesFrom` paths | 446 expanded `provides` entries |
| Entire `args` object matches published | No | Yes | Reference |
| Entire `capabilities` array matches published | No | Yes | Reference |

The exact matches include nested capability configurations. Both authored descriptors share a display name and workload kind, so those fields alone do not identify the production source. The 446 entries describe capabilities and software the Kit advertises. They are not an installed Debian package count.

## 6. Build the catalog Kit with dhio

Run these commands from the dhio repository root. The [image recipe](examples/docker-hardened-images/claude/claude-dev.image.yaml), [Kit descriptor](examples/docker-hardened-images/claude/claude-dev.kit.yaml) and [stage replacements](examples/docker-hardened-images/claude/claude-builds.yaml) are included. The first build downloads packages, Claude Code and the pinned clipboard bridge source image. No catalog checkout is needed.

```bash
claude=examples/docker-hardened-images/claude
image="$claude/claude-dev.image.yaml"
kit="$claude/claude-dev.kit.yaml"

dhio build "$image" --kit "$kit" \
  --build-replacements "$claude/claude-builds.yaml" \
  --write-lockfile claude.lock --output-image-dir ./claude-kit
```

The explicit `--kit` selects the descriptor. Its `version` argument declares `buildArg: VERSION`, so dhio reads `vars.VERSION` from the image definition. Supplying a conflicting `--kit-arg version=…` fails.

The image recipe has five build stages. dhio converts two `filesystem` stages to native paths. The separate YAML file supplies the other three. Omitting it leaves those three stages unresolved and prevents publication.

| Stage | What dhio does |
|---|---|
| `install-claude-code` | Fetch the target executable using the SHA-256 from [Anthropic's release manifest](https://downloads.claude.ai/claude-code-releases/2.1.351/manifest.json). Install it as UID and GID 1000 and create the `claude` link in the agent's PATH. |
| `clipboard-bridge` | Import the platform binary and its SBOM directory from the pinned `sbx/claude` index in section 3. This reuses Docker's compiled helper and requires access to that image on the initial build. |
| `ld.so.cache` | Generate the glibc cache in Go from the assembled image's libraries and require `libc.so.6` and `libstdc++.so.6`. |

The image assembly step runs no shell, compiler, BuildKit frontend or target program. The example checks the Claude version, bridge version and bridge commit. When changing the catalog revision, review the stages and update the release checksums and artifact pin together. The catalog sets `--dangerously-skip-permissions` in the default command. Run the workload only in an appropriately isolated sandbox.

### Build the clipboard bridge from source

Use the shell variables from section 6. The preceding example reuses a binary from Docker's published workload. To remove that dependency, build [the standalone package](examples/docker-hardened-images/claude/clipboard-bridge.yaml) from the same pinned Git commit. The worker verifies the staged Go modules and runs the upstream tests on linux/amd64, then cross-compiles for the requested targets. The source revision already declares `golang.org/x/sys v0.47.0`.

```bash
dhio package build "$claude/clipboard-bridge.yaml" \
  --runner docker --output-dir ./bridge

ref=$(jq -er .artifact ./bridge/packages.json)
sed "s|docker.io/sbx/claude@sha256:[a-f0-9]*|$ref|" \
  "$claude/claude-builds.yaml" > claude-local-builds.yaml

dhio build "$image" --kit "$kit" \
  --package-dir ./bridge --build-replacements claude-local-builds.yaml \
  --write-lockfile claude-local.lock --output-image-dir ./claude-local-kit
```

The generated replacement file pins the local OCI index. Its `includes` still selects the binary and its SPDX directory. Keep `./bridge` with the new lockfile for offline replay. The package directory also contains Debian archives for callers who want dpkg ownership through `contents.packages`. Use one installation method for the bridge in a given image.

### Where is the modified Claude YAML?

The file you maintain is `examples/docker-hardened-images/claude/claude-builds.yaml`. It describes the three replacements by stage name. dhio applies them in memory when you pass `--build-replacements`. It leaves both catalog files unchanged. The standard build embeds the resulting recipe as `/usr/share/sandbox/kit/claude/kit.dockerfile`. To save a readable copy without downloading any packages, use the variables defined above.

```bash
dhio inspect "$image" --kit "$kit" \
  --build-replacements "$claude/claude-builds.yaml" \
  --merged > bin/claude-effective.yaml
```

Look for `contents.files`, `contents.artifacts`, `paths`, `required-outputs` and `ld-so-cache`. The two remaining `filesystem` entries in `contents.builds` are intentional. The native translator turns their literal exports into path operations when loading the definition. To see that result for one platform, run the following command.

```bash
dhio inspect bin/claude-effective.yaml --kit "$kit" --platform linux/amd64 --expanded
```

The saved YAML is a dhio input with dhio-specific fields. You can use it in a new `dhio build` with `--kit` and omit `--build-replacements` because the named stages are already gone. Keep the original input files and flags when replaying a lockfile, since the lock records the replacement file separately.

## 7. Compare the staged declarations

```bash
dhio inspect --image-dir ./claude-kit --platform linux/amd64 \
  --extract-kit ./local-files
dhio inspect --base-image docker.io/sbx/claude@sha256:6991b895f412f5cdbbf061f996a85739d264b02dcc2dab6715fa3819d0810e2f \
  --platform linux/amd64 --extract-kit ./published-files

dhio inspect "$image" --kit "$kit" \
  --build-replacements "$claude/claude-builds.yaml" --merged \
  | cmp - ./local-files/kit.dockerfile
```

Each extraction creates a new directory. Both images stage the files under `/usr/share/sandbox/kit/claude/`, using the image label `com.docker.dash.kit`. The local `kit.dockerfile` contains the composed DHI YAML, including the replacement outputs and native cache directive. The expanded `kit.yaml` matches the selected platform's OCI descriptor.

### Verification for this revision

The native linux/amd64 and linux/arm64 build passed all 20 checks in `kit-tck validate` at revision `84b6ea2f`. Both platforms contained the expected executable checksums, bridge and SBOM, and a cache with 150 library names. Replaying the lockfile offline with the same inputs reproduced the same local index digest. No Claude process was started.

The local and published descriptors each had 446 provides and 11 capabilities. The local descriptor omitted Docker's `author` and `sourceUrl` values. Two package provides reflected `gh` 2.108.0 in the local build versus 2.107.0 in Docker's image. The catalog does not pin every APT package. Use a lockfile for repeatable local results.

### Obtain the published image without rebuilding

To copy the exact multi-platform image from section 3 into a new local OCI layout, use ORAS with the index digest. This downloads the published image layers. It does not execute the recipe or rebuild the image.

```bash
oras cp --to-oci-layout \
  docker.io/sbx/claude@sha256:6991b895f412f5cdbbf061f996a85739d264b02dcc2dab6715fa3819d0810e2f \
  ./claude-kit:latest
```

