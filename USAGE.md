# `dhio` CLI Usage Guide

`dhio` builds OCI container images directly from Docker Hardened Images (DHI) Debian 12 and Debian 13 YAML definitions without BuildKit, a Docker daemon, `apt-get`, `dpkg`, or root privileges.

---

## 1. Command Overview

```text
dhio <subcommand> <definition.yaml> [flags]
```

| Subcommand | Description |
|---|---|
| `dhio package build <recipe.yaml>` | Produce local Debian packages, OCI filesystem artifacts or both. See [package builds](#package-builds). |
| `dhio inspect <definition.yaml>` | Parse a definition strictly against the catalog schema and print a summary, or (`--expanded`) the fully expanded YAML for one platform (vars, `${VAR}`, `#{ }` expressions, `platforms:`/`if:` filters applied). |
| `dhio resolve <definition.yaml>` | Run the pure-Go APT dependency solver and print every resolved `.deb` (version, architecture, size, repository) plus any pruned excluded dependencies. |
| `dhio lock <definition.yaml>` | Resolve the selected platforms, cache verified payloads and save a version 2 JSON lockfile. |
| `dhio build <definition.yaml>` | Download and verify `.deb` archives, unpack them with Debian usrmerge, apply the frontend's post-extraction steps (dpkg database, trigger symlinks, CA bundle, cleanup), generate the DHI layers, config and SPDX SBOM, and write an OCI layout, a Docker tarball, SBOM files, and/or push to a registry. |
| `dhio version` | Print the version. |
| `dhio tarlist <tar>` | Print a normalized listing of a tar, gzip or zstd stream. |
| `dhio tarlist --merged <status-output> <layer> ...` | Merge layers in order, print a sorted listing with file hashes, and write the final dpkg status file. |

Flags may appear before or after the positional definition. Select a DHI definition, `--base-image REF`, or `--dockerfile PATH` as the content source. A standalone `--kit` can also supply a recipe, a declaration-only mixin or a published set.

### Composing and Auditing Inputs

| Flag | Behavior |
|---|---|
| `--mixin FILE` | Merge a native DHI YAML fragment. |
| `--mixin-dhictl-customization FILE` | Translate image customizations locally. Ignore remote IDs, destinations and targets. Preserve the name in the `com.docker.dhi.customization` label. No Docker customization API is used. |
| `--build-replacements FILE` | Replace selected stages in a DHI definition with verified downloads, OCI files, paths, symlinks or a native glibc cache. |
| `--kit FILE` | Bind a v3 Sandbox Kit descriptor to the result. |
| `--kit-arg NAME=VALUE` | Bind a declared build argument by its public name. The destination becomes a Dockerfile ARG or native DHI variable. Conflicting native values fail. Create-time arguments remain for the runtime. Build secrets are unsupported. |
| `inspect --extract-kit DIR` | Write the selected Kit files into a new directory and print their original paths and SHA-256 digests. Use `--image-dir DIR` for local output or `--base-image REF` for a registry. |
| `inspect --merged` | Print the composed local YAML before defaults, filtering and expansion. |
| `inspect --inventory --base-image REF` | Audit one platform as JSON. Also accepts `--image-dir DIR` for local output. Registry inspection accepts `--lockfile`, `--cache-dir` and `--offline`. The default platform is the host Linux architecture. |
| `resolve --plan` | Fetch verified inputs and print a replayable v2 lock as JSON. Use the same platform and resolution options on replay. |

Repeat the two mixin flags individually in the intended order. Merge maps by key. Append packages, repositories, keyrings, files, artifacts, builds, paths, symlinks and ports. Replace explicitly provided command arrays, users, groups and platforms. Native empty command lists clear inherited values. Mixins reject nulls, aliases and unknown fields. Compatibility mode uses a missing user GID equal to its UID and translates `working-directory`, `runs-as` and file `contents`. It enforces the customization schema's nonempty command and environment values. Relative file sources default to the directory of the definition, explicit Dockerfile, Kit, or first mixin in that priority order. Use `--context-dir` for a separate root.

`lock`, `resolve --plan` and `build --write-lockfile` use the same per-platform assembly and validation. The first two discard temporary layers after validation and retain the download cache. Budget build-sized temporary space. Plain `resolve` checks the package selection alone.

- `effects` lists filesystem changes relative to the base, owners of affected paths where recorded, runtime settings, environment names and completed checks. Replay checks these effects when present. Regenerate older locks when changing composition inputs or to capture the new evidence.
- `packages[].evidence` records the selected Packages index, its SHA-256, the Release payload digest and the signing key fingerprint when verified. The package inventory separates inherited and added packages and reports source versions. A missing download location becomes `NOASSERTION` in SPDX.
- `advisories` lists the OS, compatibility identifiers and package counts by likely advisory feed. A package without verified origin stays `unknown`. Coverage stays `unverified` because dhio does not run a scanner.
- Kit plans include hashes of non-secret build arguments, the validated published descriptor digest, capabilities and provides. Independent TCK results are separate. Keep secrets out of recipe variables and Kit arguments.

For prebuilt images, overlays cannot rewrite account databases or dpkg records, remove package-owned files, or overwrite package executables. Regular non-executable configuration files below `/etc` may change when the other integrity checks pass. The plan records those changes. Each artifact include must select content. A replacement Kit removes obsolete descriptors while preserving unrelated files, and Kit staging rejects collisions with the image payload.

### Supported Content Operations

Declarative `contents.builds` stages can export literal file trees from `paths` through `outputs`, with target, ownership and permissions. Outputs must be derivable without executing commands. Other stages require verified files or OCI artifacts. `--skip-builds` allows a partial ordinary image and never enables incomplete Kit publication.

The Dockerfile importer accepts a literal FROM, simple ARG substitution, single-file local COPY, USER, absolute WORKDIR, ENV and LABEL assignments, EXPOSE, STOPSIGNAL and JSON command arrays. WORKDIR creates missing directories. COPY preserves local permission bits and follows the base's actual Debian directory aliases. A new ENTRYPOINT clears an inherited CMD unless the stage supplies its own. The importer recognizes the literal echo redirection and two-stage scratch copy used by Hello and MOTD. It never invokes a shell. A standalone Kit can use an inline build or a companion Dockerfile. Supplying native content disables implicit companion lookup. An explicit recipe must be unambiguous.

### Native Builds With a Kit

Always supply `--kit` explicitly. For each declared build argument, dhio checks the explicit `--kit-arg` value, then the corresponding `vars` key named by `buildArg` after mixin merging, then the Kit default. An explicit value must agree with a defined native variable. A required argument with no value fails. Each value must be shared across platforms. Static variable references work, target-dependent expressions do not.

See the [DHI catalog Claude build](#510-build-the-dhi-catalog-claude-sandbox-kit) for named stage replacements and the [standalone Claude build](#59-build-the-standalone-claude-sandbox-kit) for a template with a native mixin.

- `requires` checks the effective native variables against the expected release before fetching inputs.
- Each `replacements` entry names exactly one `contents.builds` stage. Unknown, ambiguous or repeated names fail. Other stages keep their existing behavior.
- `contents.files` needs SHA-256 or SHA-512 checksums. `contents.artifacts` needs a SHA-256 digest and explicit `includes`. Native `paths` and `symlinks` use the usual definition context.
- `expect` adds absolute paths to check. Specify them for root diffs and stages without explicit output targets. The composed `required-outputs` also checks declared targets, modes and numeric owners. Inspecting outputs cannot establish equivalence to an arbitrary script.
- `ld-so-cache.require` lists shared library names to verify in the generated `/etc/ld.so.cache`. This generator handles standard little-endian glibc libraries on linux/amd64 and linux/arm64. It reads ELF SONAMEs in standard Debian library directories and locations listed in `/etc/ld.so.conf`. It does not create library links or hardware-specific variants.

### Kit Files in the Image

The directory is `/usr/share/sandbox/kit/<name>/`. A DHI `com.docker.dash.kit` label supplies the name when present. Otherwise dhio uses the Kit YAML filename without its extension.

| File | Contents |
|---|---|
| `kit.yaml` | Expanded descriptor, including derived provides, as published in the OCI annotation. |
| `kit.dockerfile` | Composed DHI YAML for native definitions, including mixins, build replacements and CLI package additions. For a Dockerfile build, the supplied recipe. |

A prebuilt image alone supplies no source recipe. A descriptor-only Kit or set can also have only `kit.yaml`. Keep private values out of recipes, comments, URLs and arguments because staged files are readable inside the published image.

```bash
dhio inspect --image-dir ./claude-kit --platform linux/amd64 --extract-kit ./local-files
dhio inspect --base-image docker.io/sbx/claude:latest --platform linux/arm64 --inventory
dhio inspect --base-image docker.io/sbx/claude:latest \
  --extract-kit ./official-files
```

The last command retrieves the platform matching the host architecture by default. Use `--platform linux/amd64` or `--platform linux/arm64` to choose explicitly. It writes `./official-files/kit.yaml` and, when present, `./official-files/kit.dockerfile`. Replace `:latest` with `@sha256:<digest>` to inspect an exact release.

Inventory includes `kitFiles` with image paths and SHA-256 digests. Extraction requires a single staged descriptor matching the platform annotation, uses fixed filenames and refuses an existing destination. Combine `--inventory` and `--extract-kit` to receive the full JSON report and the files in one operation.


## Package Builds

```bash
dhio package build examples/greeting-package.yaml --output-dir ./greeting --offline
dhio package build examples/docker-hardened-images/claude/clipboard-bridge.yaml --output-dir ./bridge --runner docker
```

| Option | Meaning |
|---|---|
| `--output-dir DIR` | Required new directory. It appears after every requested platform succeeds. Existing destinations are refused. |
| `--format both` | Default. Select `deb` or `oci` to produce only one format. |
| `--platform` | Repeat or separate with commas. Select from the declared targets. Supports `linux/amd64` and `linux/arm64`. Defaults to recipe platforms or linux/amd64 when omitted from both places. |
| `--runner docker` or `--runner podman` | Required for `contents.builds`. The container client starts a worker for each stage. Native file packaging has no runtime dependency. |
| `--cache-dir DIR`, `--offline` | Download verified files into the dhio cache. Offline builds require those bytes and any worker image to be present already. |
| `--source-date-epoch SECONDS` | Sets archive, image and SBOM timestamps. Defaults to `SOURCE_DATE_EPOCH` or zero. The worker also receives this value. |

### Recipe Inputs and Execution

[The greeting recipe](examples/greeting-package.yaml) shows the required `package` fields, namely `name`, `version`, `maintainer` and a one-line `description`. Use the optional `license` for an SPDX license expression. List runtime dependency names or simple Debian constraints under `package.depends`, for example `["libc6 (>= 2.36)"]`. These become Debian control metadata. OCI file imports do not resolve those dependencies.

Use `vars`, `platforms`, `paths`, `symlinks` and `contents.files` for the final package filesystem. The package version supplies `${VERSION}`. Relative `paths[].source` files are read from the recipe directory. A download requires a SHA-256 or SHA-512 checksum. Declare executable permissions explicitly.

[The clipboard bridge recipe](examples/docker-hardened-images/claude/clipboard-bridge.yaml) uses a subset of DHI pipeline syntax. It pins the source tarball, Go module files and worker image. Each stage has its own filesystem. Stage inputs belong under `/work` and only explicitly mapped regular files from `outputs` enter the package. Output files default to root ownership and mode `0644`. The maximum combined output per stage is 512 MiB.

| Step | Worker operation |
|---|---|
| `runs` | Execute a separate `/bin/sh -eu` command in the stage work directory. Files persist within the stage. Shell variables do not persist between steps. |
| `go/bump@v3` | Apply `with.deps` through `go mod edit -require` and optionally run `go mod tidy`. |
| `go/hermetic@v1` | Download and verify modules from the inputs staged as a local Go proxy at `/work/proxy`. |
| `go/build@v1` | Cross-compile one relative Go package with `with.packages`, `with.output` and optional `with.ldflags`. Uses `CGO_ENABLED=0`. |

Review recipes and worker images before executing them. The worker uses a read-only root filesystem, a temporary writable `/work`, no host mounts, no network and no Linux capabilities. The host downloads checked inputs before execution. The worker must supply `/bin/sh`, GNU-compatible `tar` and the toolchain. Tests run on `worker.platform`. A shell step receives `TARGETARCH`, `TARGETOS`, `VERSION` and `SOURCE_DATE_EPOCH`. Build tools come from the pinned worker image, separate from runtime dependencies.

This is a dhio package recipe. Stock Docker catalog package recipes may need adaptation. Unsupported fields and pipeline actions fail, including the catalog's `dpkg/source`, `dpkg/patch` and `dpkg/build` operations. This command does not publish a signed APT repository or sign provenance.

### Install Local Outputs

The CLI prints the same JSON it writes to `packages.json`. The output directory also contains per-platform SPDX 2.3 files, unsigned in-toto statements recording the recipe digest, worker and inputs, and the requested `.deb` files and/or `oci/` directory. The SBOM inventories the payload's regular files. The OCI artifact carries an additional copy of it under `/opt/docker/sbom/<name>/`.

```bash
cat > image.yaml <<'YAML'
image: local/greeting
platforms: [linux/amd64, linux/arm64]
contents:
  packages: [dhio-greeting=1.0.0-1]
YAML

dhio build image.yaml --package-dir ./greeting --offline \
  --debian-fallback=false --write-lockfile greeting.lock --output-image-dir ./image
```

`--package-dir` makes local packages available to the resolver. Request them by name. Higher eligible versions still win by default and a local package wins ties. `--prefer-declared` ranks local packages ahead of configured repositories. Keep Debian enabled if upstream runtime dependencies are needed. Archive installation records files in the dpkg database.

For an OCI import, copy the exact `artifact` value from `packages.json` into `contents.artifacts[].name`. It has the form `package://name@sha256:<index digest>`. Supply the same `--package-dir` and choose paths with `includes`. This imports files without registering a Debian package. See the [Claude example](SANDBOX_KITS.md#build-the-clipboard-bridge-from-source).

Each directory is an explicit local trust input. Only use directories from trusted producers. SHA-256 checks detect corruption and the image lock records the index digest. Anyone who can replace an unsigned index can also replace its hashes. Keep these directories for image lock replay. A build never starts a worker to regenerate a missing package.

## 2. Common Flags (`build`, `resolve`, `lock`)

| Flag | Default | Description |
|---|---|---|
| `--platform` | YAML `platforms:` | Target platform(s), repeatable: `linux/amd64`, `linux/arm64`, also `linux/386`, `linux/arm/v7`, `linux/ppc64le`, ... (mapped to dpkg architectures). |
| `--arch` | | Alias for `--platform` taking a Debian architecture (`amd64`, `arm64`, `i386`, `armhf`, ...). |
| `--cache-dir` | `<os.UserCacheDir>/dhio` | Persistent cache for APT indexes (`index/`, by-hash), keyrings (`keys/`), SHA-256-verified `.deb` files (`debs/<sha256>.deb`), downloaded files (`files/`), and complete platform artifacts (`oci/images/`). `--cache-dir ""` disables persistent storage for builds. The `lock` command requires a persistent cache. |
| `--package-dir DIR` | | Add a trusted local package output directory. Repeat for different package names. See [package builds](#package-builds). |
| `--debian-fallback` | `true` | Include upstream Debian with bundled archive keys. The Debian 12 frontend selects Bookworm and the Debian 13 frontend selects Trixie. The newest version wins across repositories. Equal versions follow parse order, with Debian first. Setting this to `false` disables implicit sources even when the definition lists none. |
| `--prefer-declared` | `false` | Rank declared repositories in declaration order ahead of Debian, then compare versions. This may select an older package. |
| `--insecure-skip-verify` | `false` | Skip OpenPGP `InRelease` verification and Release sanity checks (not recommended). |
| `--ignore-valid-until` | `false` | Accept Release files whose `Valid-Until` has passed. |
| `--no-https-upgrade` | `false` | Fetch `http://` URLs of `dhi.io` and `deb.debian.org` as written instead of upgrading them to `https://` (the written `dhi.sources` is never changed). |
| `--offline` | `false` | Use local inputs only. Cannot be combined with `--push`. Pair with `--lockfile` to avoid live APT metadata and resolve mutable or multi-platform artifact references from cache. |
| `--solver` | `frontend` | The default follows frontend name-based dependencies, skips traversal for exact pins alone, removes exclusions afterwards and reports Debian dependency gaps. `strict` searches alternatives, providers and versions, including dependencies of pins, and enforces constraints and conflicts within a step budget. |
| `--strict-excludes` | `false` | Fail when a dependency could only be satisfied by `!excluded` packages. The default lets it dangle like the frontend (105 catalog definitions rely on this). |
| `--strict-deps` | `false` | Fail when the frontend closure has unsatisfied dependencies (unknown packages, version mismatches) or `Conflicts:`/`Breaks:` violations. The default warns, because the frontend builds such images anyway. |
| `--ignore-conflicts` | `false` | Do not report (`frontend`) or enforce (`strict`) `Conflicts:`/`Breaks:`. |
| `--context-dir` | local definition directory | Restrict `paths[].source` file reads to these directories, in order. Explicit roots replace the default. Use relative paths to regular files inside the root, including when following symlinks. |
| `--package-append`, `--repository-append`, `--keyring-append` | | Extra packages, APT source lines, and keyring URLs added to every platform (apko-style). |
| `--verbose` / `-v` | `false` | Also log dangling-dependency decisions, strict-solver backtracking and each maintainer-script action. |
| `--quiet` | `false` | Suppress progress output. |

---

## 3. Subcommand Reference

### 3.1 `dhio inspect`

```bash
dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml
dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml --platform linux/arm64 --expanded     # fully expanded YAML
dhio inspect examples/docker-hardened-images/python/python-3.14-debian13.yaml --json
```

Prints name, syntax, image, variant, flavor, output mode, platforms, tags (with `suffix:` applied), run-as user, entrypoint, cmd, ports, repositories, package counts, artifacts, files, paths, and whether the definition is buildable (no `contents.builds`). Unknown YAML keys are rejected with a reference to the catalog schema.

### 3.2 `dhio resolve`

```bash
dhio resolve examples/docker-hardened-images/python/python-3.14-debian13.yaml --platform linux/amd64
dhio resolve examples/docker-hardened-images/python/python-3.14-debian13.yaml --all-platforms --json
dhio resolve my.yaml --debian-fallback=false   # strictly from contents.repositories
```

Additional flags: `--json`, `--all-platforms`.

### 3.3 `dhio lock`

```bash
dhio lock examples/docker-hardened-images/python/python-3.14-debian13.yaml -o python-3.14.lock.json
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --lockfile python-3.14.lock.json --offline --output-image-dir ./out
```

`lock` prepares each platform using the same plan as `build`. It downloads packages, the archive keyring package when available, `contents.files` and complete OCI artifacts. It pins the selected platform manifest, records package metadata and solver diagnostics, and stores the exact public keyring bytes and destinations. A file with no declared checksum is pinned on first observation. Use `--require-checksums` when creating a lock to reject such files. Declared repositories need verification keys unless you explicitly disable signature checks. Signed indexes require SHA-256. Package SHA-256 remains mandatory even with `--insecure-skip-verify`.

**Use a trusted lockfile.** Plan checksums detect accidental changes. Anyone who can replace a lock can also recalculate them. Regenerate older locks with `dhio lock`. Transfer the cache, local definition and any context files along with the lock to another host.

Replay checks the definition, expanded inputs including local file bytes, platform, CLI appends, solver, repository selection and verification settings. Repeat the same input options, including `--skip-builds` for a partial build. You may tighten `--strict-deps` and `--strict-excludes` on replay. Keep the builder version, definition path, timestamp, compression, layering, post-install and metadata flags unchanged to reproduce a digest. `--write-lockfile` saves the exact plan used, even alongside `--lockfile`.

### 3.4 `dhio build`

Choose one or more outputs from `--load`, `--output-image-dir`, `--output-tar`, `--push`, `--sbom-path`, or `--write-lockfile`.

| Flag | Default | Description |
|---|---|---|
| `--load STORE` | | Repeat for Docker, Podman or containerd using `docker`, `podman` or `containerd`. Requires a local Unix socket. |
| `--load-platform PLATFORM` | runtime platform | Select a built platform for local loads. A single built target is used directly. |
| `--docker-host`, `--docker-context` | local Docker settings | Choose a socket or a local context. |
| `--podman-host` | local service | Podman API socket. |
| `--containerd-address`, `--containerd-namespace` | `/run/containerd/containerd.sock`, `default` | Select the containerd socket and namespace. |
| `--output-image-dir <dir>` | | Atomically publish a multi-platform OCI layout to a new or empty directory. The older `--output-layout` remains an alias. |
| `--replace-layout` | `false` | Allow atomic exchange of an existing OCI layout where supported on Linux and macOS. The previous layout remains at the printed sibling path. Files, symlinks, unrelated directories and working directory ancestors are refused. |
| `--frontend-metadata` | `false` | Emulate official attribution and compliance fields for local comparisons only. Incompatible with `--push`. |
| `--output-tar <file>` | | Ordinary images only. Single-platform Docker-loadable tarball (`docker load -i`). Uses the first built platform. |
| `--push <ref>` | | Push the OCI Image Index to a registry (Docker credential helpers / `~/.docker/config.json`). |
| `--attest-sbom` | `false` | Include package details and generate unsigned SPDX in-toto statements per platform. Requires at least one of `--push`, `--output-image-dir` or `--sbom-path`. Incompatible with `--frontend-metadata` and `--skip-builds`. |
| `--tag <ref>` | `<image>:<first-tag>` | Reference embedded in `--output-tar`. Required for `--load`. |
| `--compression` | YAML `compression:`, else `gzip` for tar-only builds, else `zstd` | `zstd` (`...tar+zstd`, like official images) or `gzip`. |
| `--output` | YAML `output:`, else `layered` | `layered` (5 DHI layers plus optional overlays) or `squashed` (one layer). |
| `--source-date-epoch <unix>` | `$SOURCE_DATE_EPOCH`, else `0` | Timestamp for every tar entry, the OCI `created` field, and the SPDX `created` field. |
| `--concurrency` | `8` | Concurrent `.deb` downloads per platform. |
| `--lockfile <file>` | | Build exactly the inputs pinned by `dhio lock`. |
| `--write-lockfile <file>` | | Also write a lockfile of the inputs that were used. |
| `--sbom-path <dir>` | | Write `<short>-<os>-<arch>.spdx.json` per platform. |
| `--require-checksums` | `false` | Require a declared checksum or lockfile digest for each `contents.files` entry. If both are present, both must match. |
| `--skip-builds` | `false` | Allow missing stage outputs for ordinary images only. Incomplete Kits are refused. |
| `--skip-postinst` | `false` | Disable the frontend's trigger symlinks (`/bin/sh -> bash`, `awk`, `which`, `cc`) and the `/var/run`, `/var/lock` migration. |
| `--postinst-extended` | `false` | Also emulate Debian maintainer scripts the frontend does **not** run (`update-alternatives` links and admin files, base-files defaults such as `/etc/profile`, `/etc/shells`, `/etc/localtime`). A more complete Debian system, at the cost of byte parity with official images. |
| `--strict-file-conflicts` | `false` | Fail when two packages ship different content at one path without `Replaces:`. Default: the later package (in download-URL order) wins with a warning, like the frontend's sequential `dpkg --extract`. |
| `--sbom-packages` | `false` | List every installed `.deb` (SHA-256, PURL honoring `contents.mappings`) in the image SPDX document. Default: a container-only document like the frontend's; the package inventory lives in `/var/lib/dpkg/status`. |
| `--sbom-tool <name>` | `dhio` | `Tool:` creator string in SPDX documents (`scripts/verify-image.sh` passes `dhi/build`). |

---

### Retrieve a Published SBOM

```bash
dhio attestation sbom registry.example.org/team/app:v1 --platform linux/amd64

# Use Docker credentials and automatic discovery.
dhio attestation sbom dhi.io/python:3.14-debian13 --platform linux/amd64
```

| Image reference | Subject selection |
|---|---|
| `repository:tag` | Resolve the tag for `--platform linux/arch[/variant]`. The default is Linux on the host architecture. |
| `repository@sha256:…` with `--platform` | Select the matching manifest from an index or check the platform of a single image. |
| `repository@sha256:…` without `--platform` | Use the digest directly as the subject. This also works for a repository that stores only attestations. |

The lookup uses the OCI Referrers API or its fallback tag. It reads registry metadata and the matching statement without pulling image layers. The result on stdout is the SPDX JSON predicate. Use `--referrer sha256:…` to select a specific attestation when several match.

By default dhio looks in the image repository. For `dhi.io` images and the `docker.io/dhi/` namespace, dhio automatically tries Docker Scout if the image repository has no matching SBOM or rejects referrer access. For example, the fallback for `dhi.io/python` is `registry.scout.docker.com/dhi/python`. Both lookups use the same platform digest. An ambiguous match or a failed integrity check stops the lookup. Set `--referrer-repo` to a repository without a tag or digest to use only that repository.

An explicit Docker login for the destination registry takes precedence. For reads from `dhi.io` and `registry.scout.docker.com`, dhio can also use the username and password or personal access token saved by `docker login`. Scout can additionally use a saved `dhi.io` login. Registry bearer tokens stay scoped to their original registry. Credentials for unrelated registries and image pushes follow the existing registry-specific configuration. Access still depends on repository permissions. See [Docker's verification guide](https://docs.docker.com/dhi/how-to/verify/).

`--anonymous` bypasses Docker credentials for both lookups while allowing a standard anonymous bearer token exchange. A token service can return HTTP 200 with an empty list of permissions. The registry can then reject the request with `401 insufficient_scope`. See [Docker's registry authentication reference](https://docs.docker.com/reference/api/registry/auth/).

With `--attest-sbom`, the OCI artifact uses `application/vnd.in-toto+json` and `in-toto.io/predicate-type=https://spdx.dev/Document`. Each statement binds the final platform digest, including any Sandbox Kit layer and annotations. The runnable image index contains only the requested platforms. Enabling package details can change image digests relative to container-only SPDX. Compare against a build with `--sbom-packages` for the same embedded inventory.

The registry receives the image first. If attachment publication or read-back fails, dhio returns an error with the published image index digest. Retry the same reproducible build to complete publication. Registry access needs read and write permissions for publication and read permission for retrieval.

Standalone exports with `--sbom-path DIR --attest-sbom` contain `*.spdx.json` and `*.intoto.json`. These statements are unsigned. The reader checks the manifest and layer hashes and compares both subject digests. It also extracts DSSE payloads without verifying the signatures. Verify publisher identity separately before trusting third-party content.

## 4. What a Build Produces

For a Debian 13 definition, `dhio` emits the same layers as `dhi.io/build:2-debian13`, in the same order (verified against the official `python`, `debian-base`, `access-log-exporter`, `cephcsi` and `couchdb` images):

| Layer | Content |
|---|---|
| 0 | The APT skeleton exactly as the frontend ships it: `etc/apt/{apt.conf.d,auth.conf.d,keyrings,preferences.d,sources.list.d,trusted.gpg.d}`, the frontend's six `apt.conf.d` files, its `debian.sources`, the definition's `dhi.sources`, the `debian-archive-keyring` package's `/usr/share/keyrings/*` and `/etc/apt/trusted.gpg.d/*.asc` files (downloaded from the index, pinned in lockfiles), and the DHI keyrings dearmored at their `signed-by` paths |
| 1 | All `.deb` payloads extracted in sorted download-URL order (usrmerge-canonicalized); the frontend's dpkg database (`var/lib/dpkg/status.d/<pkg>`, `info/<pkg>.{list,md5sums,shlibs}`); `/etc/ssl/certs/ca-certificates.crt` and a headerless `/etc/ca-certificates.conf`; the trigger symlinks (`/bin/sh -> bash`, `awk -> mawk\|gawk`, `which -> which.gnu`, `cc -> gcc`), `/var/run -> /run`, `/var/lock -> /run/lock`; per-package SPDX documents for `contents.mappings` packages; the frontend's cleanup (localized man pages, `usr/share/locale/*`, `usr/share/doc` files except `copyright`, setuid bits except `sudo`) |
| 2 | `etc/passwd`, `etc/group`, `etc/shadow` in the frontend's format (`root` only with `accounts.root`, `/bin/sh` shells, `nobody` appended, `shadow:x:42:`), home directories with `users[].mode` |
| optional | One layer per `contents.files` entry, then one per `contents.artifacts` entry, then one per `paths:`/`symlinks:` entry, each recorded as a BuildKit-style diff against the layers beneath: unchanged entries are dropped, an operation that changes nothing yields an empty layer, and parent directories created for a `contents.files` entry take the file's uid/gid |
| 3 | `var/lib/dpkg/status` (sorted concatenation of `status.d/*` with `Status: install ok installed`) |
| 4 | `etc/os-release`, `opt/docker/.license.txt`, `opt/docker/def/.def.<short>.yaml` (the definition as the frontend embeds it: re-serialized in the frontend's field order after expanding vars, `${VAR}` and `#{ }` for the platform, `image: dhi/<repo>`, tags longest first, computed annotations) and `opt/docker/sbom/<short>/.spdx.<short>.json` (compact, container-only SPDX 2.3) |

With `output: squashed` or `--output squashed` the builder emits one layer. OCI configuration includes the runtime user, environment, command, entrypoint, working directory, stop signal and exposed ports. Local output retains catalog references, version and chain ID, identifies `dhio` as the builder, and omits Docker authorship and CIS compliance claims. The verifier uses `--frontend-metadata --sbom-tool dhi/build` solely to compare with the frontend.

What the frontend does **not** do, and `dhio` therefore does not do by default: run maintainer scripts. There are no `update-alternatives` links or admin files, no base-files defaults (`/etc/profile`, `/etc/motd`), no `/etc/shells`, no `/etc/localtime`, no `ldconfig` cache, no OpenSSL hash symlinks, no debconf, no `pam-auth-update`. `--postinst-extended` adds a deterministic emulation of the first four groups for people who want a more complete Debian system than the official images provide.

Timestamps and chain IDs differ from official builds. The public catalog also lacks the private `tests:` block embedded by Docker.

---

## 5. Examples

### 5.1 Build Python 3.14 on Debian 12 and Debian 13

Both runtime definitions come from the [same DHI catalog revision](https://github.com/docker-hardened-images/catalog/tree/b8975b1e44ff452dcc5f905acdb47d5ce7e0b472/image/python). They pin Python **3.14.11** and support `linux/amd64` and `linux/arm64`. Run these examples from the dhio repository root with the rebuilt `dhio` on your PATH.

| Runtime example | How Python is installed | Interpreter |
|---|---|---|
| [Debian 12 (Bookworm), legacy](examples/docker-hardened-images/python/python-3.14-debian12.yaml) | Debian supplies OS libraries. `contents.artifacts` copies `opt/**` from a digest-pinned `dhi.io/pkg-python` image. | `/opt/python/bin/python3` |
| [Debian 13 (Trixie), new](examples/docker-hardened-images/python/python-3.14-debian13.yaml) | `contents.packages` requests versioned Python packages from the DHI APT repository alongside Debian packages. | `/usr/bin/python3` |

The first build needs network access. If the legacy artifact pull requires authentication, sign in with `docker login dhi.io` before retrying. Each tar build defaults to the host architecture. The two commands write distinct tags, archives and lockfiles.

#### Debian 12 With the Legacy OCI Artifact

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian12.yaml \
  --output-tar python-3.14-debian12.tar \
  --tag local/dhi-python:3.14-debian12 \
  --write-lockfile python-3.14-debian12.lock.json
```

#### Debian 13 With Native Debian Packages

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --output-tar python-3.14-debian13.tar \
  --tag local/dhi-python:3.14-debian13 \
  --write-lockfile python-3.14-debian13.lock.json
```

#### Load and Compare the two Runtimes With Docker

This optional check prints the interpreter path, Python version and `/etc/os-release` for each image. It uses Python directly so it works without a shell in the image.

```bash
for distro in debian12 debian13; do
  docker load -i "python-3.14-$distro.tar"
  docker run --rm "local/dhi-python:3.14-$distro" python3 -c \
    'import sys; print(sys.executable, sys.version.split()[0]); print(open("/etc/os-release").read())'
done
```

Expect Python `3.14.11` in both images. The legacy recipe declares `ID=debian` and `VERSION_ID=12`. The newer recipe declares `ID=dhi`, `ID_LIKE=debian` and `VERSION_ID=13`. The legacy Python runtime is tracked separately from the dpkg database. On Debian 13 the Python packages appear in dpkg.

#### Replay a Build Offline

Keep the lockfile and the cache from the original build. The Debian 12 recipe pins a multi-platform OCI index. Its lockfile identifies the cached Python manifest for the selected architecture. Use the same architecture for replay.

```bash
for distro in debian12 debian13; do
  dhio build "examples/docker-hardened-images/python/python-3.14-$distro.yaml" --offline \
    --lockfile "python-3.14-$distro.lock.json" \
    --output-tar "replay-$distro.tar" --tag "local/dhi-python:3.14-$distro"
  cmp "python-3.14-$distro.tar" "replay-$distro.tar"
done
```

### 5.2 Build a `-dev` Image and Use it Like the Official One

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13-dev.yaml --platform linux/amd64 --output-tar dev.tar --tag local/python:3.14-dev --compression gzip
docker load -i dev.tar
docker run --rm local/python:3.14-dev sh -c 'awk --version | head -1; which which; apt-get update -qq && apt-get install -y -qq jq && jq --version'
```

### 5.3 Multi-arch OCI Layout With Zstd Layers, SBOMs and a Lockfile

```bash
for distro in debian12 debian13; do
  dhio build "examples/docker-hardened-images/python/python-3.14-$distro.yaml" \
    --platform linux/amd64,linux/arm64 \
    --output-image-dir "./out-$distro" --sbom-path "./sbom-$distro" \
    --write-lockfile "./python-3.14-$distro-multi.lock.json"
  jq . "./out-$distro/index.json"
done
```

### 5.4 Definitions that Reference Files in the Catalog (`paths[].source`)

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/docker-hardened-images/catalog.git
(cd catalog && git sparse-checkout set --no-cone '/image/debian-base/debian-13/*')
dhio build catalog/image/debian-base/debian-13/13-dev.yaml --context-dir catalog --output-tar base-dev.tar
```

Use `--context-dir catalog` for paths relative to the checkout root. The default context is the directory containing the definition.

### 5.5 Add Packages or Repositories From the Command Line

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --package-append libpq5,curl --output-tar out.tar
dhio resolve examples/docker-hardened-images/python/python-3.14-debian13.yaml \
  --repository-append 'deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb trixie main' \
  --keyring-append https://packages.redis.io/gpg --package-append redis-server
```

### 5.6 Air-gapped, Reproducible Rebuilds

```bash
dhio lock examples/docker-hardened-images/python/python-3.14-debian13.yaml --cache-dir ./cache -o 3.14.lock.json  # online, once
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --cache-dir ./cache --lockfile 3.14.lock.json --offline --output-image-dir ./out
```

### 5.7 Push Directly to a Registry

```bash
dhio build examples/docker-hardened-images/python/python-3.14-debian13.yaml --platform linux/amd64,linux/arm64 --push ghcr.io/my-org/dhi-python:3.14.11-debian13
```

### 5.8 Verify Against the Official Image

```bash
docker login dhi.io
scripts/verify-image.sh examples/docker-hardened-images/python/python-3.14-debian13.yaml     dhi.io/python:3.14.11-debian13     linux/amd64 scripts/probes/python.py
scripts/verify-image.sh examples/docker-hardened-images/python/python-3.14-debian13-dev.yaml dhi.io/python:3.14.11-debian13-dev linux/amd64 scripts/probes/debian-dev.sh
scripts/verify-image.sh catalog/image/debian-base/debian-13/13-dev.yaml dhi.io/debian-base:trixie-dev linux/amd64 scripts/probes/debian-dev.sh -- --context-dir catalog
scripts/verify-image.sh catalog/image/access-log-exporter/debian-13/0-dev.yaml dhi.io/access-log-exporter:0-dev linux/amd64 scripts/probes/debian-dev.sh -- --context-dir catalog
```

```bash
# A definition with pins, exclusions, two repositories and 19 paths entries (24 layers):
(cd catalog && git sparse-checkout add '/image/nominatim/*')
scripts/verify-image.sh catalog/image/nominatim/debian-13/5.3.yaml dhi.io/nominatim:5-debian13 linux/amd64 -- --context-dir catalog
```

The recorded comparisons matched layer counts, package versions and successful probe output. The embedded definition differed in one path. Use `STRICT=1` and a narrow `ALLOWLIST` of expected paths to enforce filesystem parity. Missing catalog-relative definitions are fetched from GitHub.

### 5.9 Build the Standalone Claude Sandbox Kit

Run from the dhio repository root. [The local Sandbox Kit example](examples/sandbox-kit-spec/claude) contains the upstream [descriptor](examples/sandbox-kit-spec/claude/claude.yaml), [companion Dockerfile](examples/sandbox-kit-spec/claude/claude.dockerfile) and both scripts. The [dhio content mixin](examples/sandbox-kit-spec/claude/claude-content.yaml) installs Claude Code 2.1.316 and the Agent SDK 0.3.316 from checksummed downloads. The explicit base image disables companion Dockerfile discovery. No sibling checkout, private pins file, npm installation or BuildKit frontend is required.

```bash
kit=examples/sandbox-kit-spec/claude
dhio build --base-image dhi.io/sbx-templates:claude-code-docker \
  --kit "$kit/claude.yaml" --mixin "$kit/claude-content.yaml" \
  --context-dir "$kit" --require-checksums \
  --write-lockfile claude-standalone.lock --output-image-dir ./claude-standalone
```

The mixin pins the descriptor's default version. When updating Claude, update the version, both Linux binary checksums and the matching SDK tarball and checksum together. The first build needs access to the template image, Claude downloads and the npm registry.

### 5.10 Build the DHI Catalog Claude Sandbox Kit

This example builds Claude Code 2.1.351 from the local [DHI image definition](examples/docker-hardened-images/claude/claude-dev.image.yaml) and [Kit descriptor](examples/docker-hardened-images/claude/claude-dev.kit.yaml). The image's `VERSION` supplies the Kit version.

```bash
claude=examples/docker-hardened-images/claude
dhio build "$claude/claude-dev.image.yaml" \
  --kit "$claude/claude-dev.kit.yaml" \
  --build-replacements "$claude/claude-builds.yaml" \
  --write-lockfile claude.lock --output-image-dir ./claude-kit
```

The [replacement file](examples/docker-hardened-images/claude/claude-builds.yaml) imports the clipboard bridge from a pinned published image. The [Claude walkthrough](_SANDBOX_KITS.md#build-the-clipboard-bridge-from-source) also shows how to compile it from the bundled package recipe.

Both workflows preserve the upstream launch setting that skips permission prompts. Only run these Kits in a suitably isolated sandbox. Add `--platform linux/amd64` or `--platform linux/arm64` to build one architecture.

---

## 6. Troubleshooting

| Issue | Cause & Fix |
|---|---|
| `definition declares contents.builds ...` | Supply `--build-replacements` for remaining stages. A partial ordinary image can use `--skip-builds`. |
| `parse definition yaml (unknown keys are rejected ...)` | A key is not in the catalog schema (`.spec.json`). Fix the typo (e.g. `contents` vs `content` under `paths`). |
| `paths[N] "...": source file "..." not found` | `paths[].source` is relative to the catalog checkout root. Pass `--context-dir <checkout>`. |
| `package X not found in index` | Only requested packages are errors (the frontend would silently drop them). Keep `--debian-fallback=true` (default) if `X` is an upstream Debian package not rebuilt in `dhi.io/deb/debian/main`, or check the binary package name in `Packages.gz`. |
| `warning: unsatisfied dependency (installed anyway, like the frontend): A -> B` | The frontend closure contains `A` but nothing satisfying `B` (unknown package, version mismatch, or `B`'s providers were never followed because `A` is an exact-pinned request). This is what the official image looks like too. `--strict-deps` makes it an error; `--solver strict` searches for a consistent closure. |
| `warning: conflicting packages (installed anyway, like the frontend): A conflicts with B` | Both packages are in the frontend closure. `--strict-deps` fails, `--ignore-conflicts` silences, `--solver strict` picks another provider or version when one exists. |
| `... satisfiable only by '!'-excluded packages (strict excludes enabled)` | Drop `--strict-excludes`; the frontend lets such dependencies dangle (and still installs the excluded package's own dependencies). |
| `unsatisfied dependency of A (v): B (...)` with `--solver strict` | No consistent closure exists (for example `nominatim`: `osm2pgsql` needs `python3`, every provider of which conflicts with the requested `python-3.14`). Use the default solver, which reproduces the official image, or change the package set. |
| `Release expired: Valid-Until ...` | The repository metadata is stale or replayed. Re-run later, or `--ignore-valid-until` if you understand the risk. |
| `Release Suite=... does not match requested suite` | A repository served the wrong suite at the requested path (repository-swap protection). |
| `repository X is signed by <fingerprint>, which is not among contents.keyring` | Add the signing key URL to `contents.keyring` (or `--keyring-append`). |
| `warning: contents.files[N] ... has no checksum` | The catalog entry is unchecksummed. `dhio lock` records the observed digest; `--require-checksums` makes it an error. |
| `warning: file conflict: <path> ...` (or the same text as an error) | Two packages ship different content at one path without `Replaces:`. By default the later package wins, as in the frontend; `--strict-file-conflicts` turns it into an error so you can fix the package set. |
| `docker load` fails with a zstd layer error | Use `--compression gzip` for `--output-tar` (automatic for tar-only builds). |
| Cross-arch `docker run` fails with `exec format error` | Pass `--platform linux/$(go env GOARCH)` or enable QEMU binfmt. |
| `offline mode: ... is not in the cache` | Populate the cache with an online `dhio lock`/`build` first. |
