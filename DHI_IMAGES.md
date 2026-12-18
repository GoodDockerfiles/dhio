# DHI Images, Packages and Official Way to Customize DHIs

This document explains how Docker Hardened Images (DHI) package software, what `http://dhi.io/deb/debian/main` is, how [`docker-hardened-images/catalog/tree/main/package`](https://github.com/docker-hardened-images/catalog/tree/main/package) relates to regular Debian packages, and what kinds of packages can (and cannot) be added via `dhictl customization create` (using [`image/python/debian-13/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian13.yaml) as the primary example).

---

## 1. What Is `http://dhi.io/deb/debian/main`?

In [`image/python/debian-13/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian13.yaml) (and other Debian 13 DHI definitions such as `image/debian-base/debian-13/13-dev.yaml`), the base tag declares:

```yaml
contents:
  repositories:
    - deb [signed-by=/usr/share/keyrings/dhi-deb-main.gpg] http://dhi.io/deb/debian/main trixie main
  keyring:
    - https://dhi.io/keyring/dhi-deb-gpg.D46852F6925E9F71.key
```

**`http://dhi.io/deb/debian/main` is Docker's own curated, DHI-built, and DHI-signed Debian 13 (`trixie`) APT repository (`dhi-deb`) — not a passive mirror of upstream `deb.debian.org`.**

It combines **two categories of `.deb` packages** in one unified `trixie main` repository:

1. **DHI-rebuilt and security-patched Debian 13 packages** (carrying a `+dhi<N>` version suffix)
2. **DHI-native custom `.deb` packages** built directly from upstream open-source projects (including language runtimes like `python-3.14` and CLI tools like `uv`, `gosu`, `gh`, `yq-go`, `dhictl`)

### Observed Repository Metadata (Live Snapshot)

Inspecting `https://dhi.io/deb/debian/main/dists/trixie/Release` and `main/binary-amd64/Packages.gz`:

| Property | Observed Value |
|---|---|
| `Origin` / `Label` | `dhi-deb` / `DHI` |
| `Suite` / `Codename` | `trixie` / `trixie` |
| `Components` | `main` |
| `Architectures` | `amd64`, `arm64`, `source` |
| Total `.deb` entries (`amd64`) | ~66,752 versioned entries (multiple retained versions per package) |
| Unique binary package names (`amd64`) | ~8,931 unique packages (vs. ~65,000+ in full upstream Debian Trixie) |
| Maintainer across all entries | `Docker Hardened Images <dhi@docker.com>` (100% of entries) |

#### Concrete Examples Observed in `dhi.io/deb/debian/main`

| Category | Example Package | Example Version in `Packages.gz` | Origin in `catalog/package` |
|---|---|---|---|
| **DHI-rebuilt Debian 13** | `curl` | `8.14.1-2+deb13u7+dhi2` | `package/deb/main/curl/` |
| **DHI-rebuilt Debian 13** | `git` | `1:2.47.3-0+deb13u1+dhi4` | `package/deb/main/git/` |
| **DHI-rebuilt Debian 13** | `sqlite3` | `3.46.1-7+deb13u2+dhi6` | `package/deb/main/sqlite3/` |
| **DHI-rebuilt Debian 13** | `jq` | `1.8.2-1+deb13u0+dhi1` | `package/deb/main/jq/` |
| **DHI-rebuilt Debian 13** | `libpq5` | `19.0-0+dhi` | `package/deb/main/postgresql-19/` |
| **DHI-rebuilt Debian 13** | `postgresql-client` | `17+278+deb13u1+dhi0` | `package/deb/main/postgresql-common/` |
| **DHI-rebuilt Debian 13** | `libxml2` | `2.12.7+dfsg+really2.9.14-2.1+deb13u3+dhi3` | `package/deb/main/libxml2/` |
| **DHI-rebuilt Debian 13** | `libxslt1.1` | `1.1.35-1.2+deb13u3+dhi2` | `package/deb/main/libxslt/` |
| **DHI-native custom `.deb`** | `python-3.14` | `3.14.11-0` | `package/deb/main/python/debian-13/` |
| **DHI-native custom `.deb`** | `python3-pip` | `26.3.1-0` | `package/deb/main/python3-pip/debian-13/` |
| **DHI-native custom `.deb`** | `uv` | `0.13.13-2` | `package/main/uv/debian-13/` |
| **DHI-native custom `.deb`** | `gh` | `2.107.0-0` | `package/main/gh/debian-13/` |
| **DHI-native custom `.deb`** | `gosu` | `1.20.0-6` | `package/main/gosu/debian-13/` |
| **DHI-native custom `.deb`** | `yq-go` | `4.54.3-6` | `package/main/yq-go/debian-13/` |
| **DHI-native custom `.deb`** | `dhictl` | `0.0.14-2` | `package/main/dhictl/debian-13/` |

---

## 2. How `catalog/package/` Relates to Debian Packages and `dhi.io/deb/debian/main`

In [`docker-hardened-images/catalog/tree/main/package`](https://github.com/docker-hardened-images/catalog/tree/main/package), there are **three distinct categories** of package definitions:

### 2.1 `package/deb/main/<name>/debian-13/` *(rebuilt Debian packages)*
- Takes upstream Debian `.dsc` + `.orig.tar.xz` source packages (from `deb.debian.org/debian/pool/...` with pinned SHA-256 checksums), applies DHI security backports, hardening patches, and provenance/SBOM generation, and builds them into `<debian-ver>+dhi<N>` `.deb` packages published to `http://dhi.io/deb/debian/main`.
- Example: `package/deb/main/apt/debian-13/3.yaml` fetches `apt_3.0.4.dsc` / `apt_3.0.4.tar.xz` and builds `apt 3.0.4+deb13u0+dhi0`.
- *(The Alpine equivalent lives under `package/apk/`, building `.apk` packages for Alpine-based DHI images such as `alpine-3.22` and `alpine-3.23`.)*

### 2.2 `package/main/<name>/<distro>/` *(DHI-native custom packages — hundreds of tools/runtimes)*
- Builds upstream open-source projects directly from source into `.deb` (via `debhelper` for `debian-13`) or `.apk` (for Alpine) packages and publishes them into the **same** `http://dhi.io/deb/debian/main` repository alongside the rebuilt Debian packages.
- Example: `package/main/uv/debian-13/0.yaml` compiles `uv` from Rust source in a build stage named `uv.deb` and produces `uv_0.13.13-2_amd64.deb` in `pool/trixie/main/u/uv/`.
- Other examples in `package/main/` that appear directly as `.deb` packages in `dhi.io/deb/debian/main`: `uv`, `gh`, `gosu`, `yq-go`, `dhictl`, `trivy`, `helm`, `kubectl`, `rclone`, `git-lfs`, etc.

### 2.3 Top-Level Legacy OCI-Artifact Packages (`package/python/debian-12/`, `package/golang/`, `package/node/`, etc.)

Directly under `catalog/package/` (outside `deb/`, `apk/`, and `main/`), eight legacy package directories remain for **older** distributions (`debian-12` and `alpine-3.22`):

- `package/binutils/`
- `package/datawire-envoy/`
- `package/expat/`
- `package/go-yq/`
- `package/golang/`
- `package/gradle/`
- `package/node/`
- `package/python/`

#### How a Legacy OCI-Artifact Package Is Built (`package/python/debian-12/3.14.yaml`)
Instead of producing `.deb` files for an APT repository, a legacy package definition compiles upstream source into a standalone **OCI image** (`dhi.io/pkg-<name>`) whose filesystem contains a self-contained `/opt` prefix and SBOM metadata:

1. **Source verification & patching**: `package/python/debian-12/3.14.yaml` downloads `Python-3.14.11.tar.xz` and its `.sigstore` bundle, verifies the signature offline with `cosign/verify-blob@v1` (`hugo@python.org`), and applies CVE patches from `package/python/patch/`.
2. **Bundled wheel replacement**: Replaces `ensurepip`'s bundled `pip`, `setuptools`, and `wheel` `.whl` archives with SHA-256-pinned wheels downloaded from `files.pythonhosted.org`.
3. **Custom `/opt` compilation**: Compiles CPython from source with `--prefix=/opt/python-3.14.11 --enable-shared --with-lto --with-ensurepip`, links `/opt/python -> /opt/python-3.14.11`, strips binaries, and removes tests/`.pyc`/static archives.
4. **SBOM & OCI output**: Emits SPDX metadata (`purl: pkg:dhi/python@3.14.11`) into `/opt/docker/sbom` and publishes `/opt` + `/opt/docker/sbom` as the OCI image `dhi.io/pkg-python:3.14.11-debian12`.
5. **Consumption by downstream images**: `image/python/debian-12/3.14.yaml` copies `/opt/**` out of that digest-pinned OCI image using `contents.artifacts`:
   ```yaml
   contents:
     packages:
       - base-files
       - ca-certificates
       # ... Debian 12 shared libraries ...
     artifacts:
       - name: dhi.io/pkg-python:3.14.11-debian12@sha256:b2108325734efd5d4cde3e59965b0ca9ebe3ac6de9fee2e8f6886b13fff5bb4b
         includes:
           - opt/**
         uid: 0
         gid: 0
   ```
6. **Workaround for vulnerable OS packages in `-dev` images**: Because Debian 12 did not have `dhi.io/deb/debian/main` to serve patched OS packages, `image/python/debian-12/3.14-dev.yaml` had to explicitly exclude upstream Debian 12 `binutils` packages (`!binutils`, `!libbinutils`, `!binutils-common`, etc.) in `contents.packages` and overlay `dhi.io/pkg-binutils:2.46-debian12@sha256:...` via `contents.artifacts` to eliminate CVEs.

#### How Debian 13 Replaced This (`package/deb/main/python/debian-13/3.14.yaml`)
On **Debian 13**, DHI replaced the `/opt`-in-OCI pattern with proper FHS `.deb` packages:
- `package/deb/main/python/debian-13/3.14.yaml` uses `debhelper` (`package/deb/main/python/debian-13/debian/`) to build split Debian binary packages: `python-3.14`, `python-3.14-minimal`, `libpython-3.14`, `libpython-3.14-minimal`, `libpython-3.14-stdlib`, and `libpython-3.14-dev`.
- `pip`, `setuptools`, and `wheel` are decoupled into their own independently versioned `.deb` packages under `package/deb/main/python3-pip/`, `package/deb/main/python3-setuptools/`, and `package/deb/main/python3-wheel/`.
- All of those `.deb` packages are published into `http://dhi.io/deb/debian/main`, so [`image/python/debian-13/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian13.yaml) installs everything through `contents.packages` with **no** `contents.artifacts`.

---

## 3. Legacy DHI Image Structure (Debian 12) vs. New DHI Image Structure (Debian 13)

Comparing [`image/python/debian-12/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian12.yaml) (and `3.14-dev.yaml`) against [`image/python/debian-13/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian13.yaml) (and `3.14-dev.yaml`) highlights the architectural shift between legacy DHI images and the newer Debian 13 DHI architecture:

### 3.1 Side-by-Side Comparison

| Dimension | Legacy Structure (`debian-12`, e.g. `python/debian-12/3.14`) | New Structure (`debian-13`, e.g. `python/debian-13/3.14`) |
|---|---|---|
| **Build frontend** | `# syntax=dhi.io/build:2-debian12` | `# syntax=dhi.io/build:2-debian13` |
| **APT repository** | Upstream Debian 12 (`bookworm`) repos; no `contents.repositories` or `contents.keyring` declared | Docker's signed APT repo: `deb [signed-by=/usr/share/keyrings/dhi-deb-main.gpg] http://dhi.io/deb/debian/main trixie main` + `dhi-deb-gpg` keyring |
| **How Python is installed** | Copied from a digest-pinned OCI artifact (`contents.artifacts: dhi.io/pkg-python:3.14.11-debian12@sha256:...`, `includes: [opt/**]`) | Installed as native `.deb` packages via `contents.packages` (`python-3.14`, `python-3.14-minimal`, `libpython-3.14*`, `python3-pip*`, `python3-setuptools*`, `python3-wheel*`); **no** `contents.artifacts` |
| **Filesystem layout** | Non-standard `/opt/python` (symlink to `/opt/python-3.14.11`) | Standard Linux FHS (`/usr/bin`, `/usr/lib`, etc.) managed by `dpkg` |
| **Environment variables** | Must override `PATH: /opt/python/bin:...` and `LD_LIBRARY_PATH: /opt/python/lib` so the OS finds Python and `libpython` | Only `PYTHON_VERSION` and `SSL_CERT_FILE`; **no** `PATH` or `LD_LIBRARY_PATH` overrides needed because binaries/libraries live in standard `/usr` paths |
| **`dpkg` / `apt` visibility** | `/opt/python` is invisible to `dpkg`/`apt` (tracked via custom `/opt/docker/sbom` with `pkg:dhi/python@...`) | Fully tracked in `dpkg`'s status database with real Debian package dependencies, versions, and subpackages |
| **Runtime vs. `-dev` granularity** | Same monolithic `dhi.io/pkg-python` artifact in both runtime and `-dev` images | Clean `.deb` split: `libpython-3.14-dev` and `libc6-dev` are only installed in `3.14-dev.yaml`, keeping runtime smaller |
| **Patching `pip` / `setuptools` / `wheel`** | Bundled inside `dhi.io/pkg-python` (requires rebuilding the whole Python OCI artifact) | Independent `.deb` packages (`python3-pip`, `python3-setuptools`, `python3-wheel`) patched and versioned independently (`PIP_VERSION`, `SETUPTOOLS_VERSION`, `WHEEL_VERSION`) |
| **CVE patching of base OS packages** | Must exclude vulnerable Debian 12 packages (`!binutils`, `!libbinutils`, ...) and overlay `dhi.io/pkg-binutils` via `contents.artifacts` | Patched directly inside `dhi.io/deb/debian/main` as `+dhi<N>` `.deb` rebuilds — no `!binutils` exclusions or artifact overlays needed |
| **`/etc/os-release` identity** | `id: debian` (no `id-like`), `version-id: "12"`, `version-codename: bookworm` | `id: dhi`, `id-like: debian`, `version-id: "13"`, `version-codename: trixie` |
| **Tag ownership** | Explicit distro-qualified tags only (`3-debian12`, `3.14-debian12`, `3.14.11-debian12`) | Owns the primary floating tags (`3.14`, `3.14.11`, `3.14-debian`, `3.14-debian13`, `3.14.11-debian`, `3.14.11-debian13`) |

### 3.2 Concrete Walkthrough: Python 3.14 Package Definitions (Debian 12 vs. Debian 13)

Both formats start from the same upstream CPython source tarball (`https://www.python.org/ftp/python/3.14.11/Python-3.14.11.tar.xz`, Sigstore-verified via `cosign/verify-blob@v1` against `hugo@python.org`), but they package and deliver it completely differently:

#### Legacy Format (Debian 12): [`package/python/debian-12/3.14.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/python/debian-12/3.14.yaml)
- **Consumed by**: [`image/python/debian-12/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian12.yaml) and `3.14-dev.yaml`
- **Build output**: A single monolithic **OCI image artifact** (`dhi.io/pkg-python:3.14.11-debian12`), referenced by SHA-256 digest under `contents.artifacts` (`includes: [opt/**]`).
- **How it builds Python**:
  - Applies patches from `package/python/patch/`.
  - Downloads SHA-256-pinned `pip`, `setuptools`, and `wheel` `.whl` files from `files.pythonhosted.org` and patches them directly into `Lib/ensurepip/_bundled/`.
  - Compiles with `--prefix=/opt/python-3.14.11 --enable-shared --with-lto --with-ensurepip`, symlinks `/opt/python -> /opt/python-3.14.11`, and writes SPDX SBOM files into `/opt/docker/sbom`.
  - Copies `/opt` into the runtime and `-dev` images as raw files (outside `dpkg`).

#### New Format (Debian 13): [`package/deb/main/python/debian-13/3.14.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/deb/main/python/debian-13/3.14.yaml) + Companion `.deb` Definitions
- **Consumed by**: [`image/python/debian-13/3.14.yaml`](examples/docker-hardened-images/python/python-3.14-debian13.yaml) and `3.14-dev.yaml`
- **Build output**: Even though `package/deb/main/python/debian-13/3.14.yaml` still uses `image: dhi.io/pkg-python` (`3.14.11-0-debian13`) as its build wrapper, its build stage runs `dpkg/build@v1` with `debhelper` (`package/deb/main/python/debian-13/debian/{control.in,rules,*.install.in}`) and publishes **7 binary `.deb` packages** (source package `python-3.14`, version `3.14.11-0`) into `http://dhi.io/deb/debian/main`:
  - **Runtime `.deb`s** (installed in both `3.14.yaml` and `3.14-dev.yaml`):
    - `python-3.14`
    - `python-3.14-minimal`
    - `libpython-3.14`
    - `libpython-3.14-minimal`
    - `libpython-3.14-stdlib`
  - **Dev `.deb`s** (split out so runtime stays minimal):
    - `libpython-3.14-dev` *(installed in `3.14-dev.yaml`)*
    - `python-3.14-dev`
- **Companion `.deb` definitions** (decoupled from CPython and published independently to `http://dhi.io/deb/debian/main`):
  - [`package/deb/main/python3-pip/debian-13/26.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/deb/main/python3-pip/debian-13/26.yaml) -> `python3-pip`, `python3-pip-whl`
  - [`package/deb/main/python3-setuptools/debian-13/82.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/deb/main/python3-setuptools/debian-13/82.yaml) -> `python3-setuptools`, `python3-setuptools-whl`
  - [`package/deb/main/python3-wheel/debian-13/0.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/deb/main/python3-wheel/debian-13/0.yaml) -> `python3-wheel`, `python3-wheel-whl`
- **Notable `debian/rules` & `debian/control.in` details**:
  - Builds with `DEB_BUILD_MAINT_OPTIONS = hardening=+all`, `--prefix=/usr` (standard Linux FHS), `--enable-optimizations`, `--with-lto`, `--enable-shared`, and `--with-computed-gotos`.
  - Sets `py_cv_module__hmac=n/a` so HMAC uses OpenSSL rather than CPython's built-in `_hmac` (required for FIPS mode compliance).
  - Builds with `--without-ensurepip --with-wheel-pkg-dir=/usr/share/python-wheels/`, so `ensurepip` / `python3 -m venv` reads wheels from `/usr/share/python-wheels/` (provided by `python3-pip-whl`, `python3-setuptools-whl`, and `python3-wheel-whl`) rather than bundling wheels inside CPython.
  - Uses Debian `Provides:` / `Conflicts:` virtual tokens (e.g., `Provides: python3.14 (= ${binary:Version}), dhi-python3` and `Conflicts: python3, python3.14, dhi-python3`) so DHI's Python minor versions satisfy Debian package dependencies while remaining mutually exclusive with upstream Debian's `python3` and with other DHI Python minors.
  - Applies CVE backports from `package/deb/main/python/patch/` and records them directly in the Debian package changelog (`dpkg/bump@v1` + `dch -a`).

### 3.3 OCI Format & Contents of `dhi.io/pkg-python` (Full OCI Container Image vs. Custom OCI Artifact)

Both `dhi.io/pkg-python:3.14.11-debian12` (legacy) and `dhi.io/pkg-python:3.14.11-0-debian13` (new) are published as **standard OCI container images** — **not** OCI artifacts using a custom `artifactType` or non-image `mediaType`:

- **Index `mediaType`**: `application/vnd.oci.image.index.v1+json` (`linux/amd64` + `linux/arm64`)
- **Manifest `mediaType`**: `application/vnd.oci.image.manifest.v1+json` (no `artifactType` field)
- **Config `mediaType`**: `application/vnd.oci.image.config.v1+json`
- **Layer `mediaType`**: `application/vnd.oci.image.layer.v1.tar+zstd`
- **Manifest provenance annotations**: Both carry `com.docker.dhi.definition` pointing back to their catalog definition (`package/python/debian-12/3.14` vs. `package/deb/main/python/debian-13/3.14`), along with `com.docker.dhi.distro`, `com.docker.dhi.compliance: cis`, `com.docker.dhi.name: dhi/pkg-python`, and `org.opencontainers.image.*` metadata.

Despite sharing the exact same OCI image media types, their **internal filesystems and runtime behavior are completely different**:

#### A. Legacy `dhi.io/pkg-python:3.14.11-debian12` — A Full-Fledged, Runnable OCI Container Image
- **Layers**: 6 `tar+zstd` layers (~23.5 MB compressed on `amd64`).
- **Config (`linux/amd64`)**:
  ```json
  {
    "architecture": "amd64",
    "os": "linux",
    "config": {
      "User": "0",
      "Env": [
        "LD_LIBRARY_PATH=/opt/python/lib",
        "PATH=/opt/python/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
        "PYTHON_VERSION=3.14.11",
        "SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt"
      ],
      "Entrypoint": null,
      "Cmd": null,
      "WorkingDir": "/"
    },
    "rootfs_layers": 6
  }
  ```
- **Filesystem**: Contains a real Debian 12 runtime rootfs (`base-files`, `ca-certificates`, `libc6`, `libffi8`, `libsqlite3-0`, `zlib1g`, `/etc/os-release`, `/lib`, `/lib64`, etc.) **plus** the compiled Python tree under `/opt/python-3.14.11` (symlinked at `/opt/python`) and `/opt/docker/sbom/.spdx.json`.
- **Why DHI calls it an "artifact" in `image/python/debian-12/3.14.yaml`**: In DHI's build YAML schema, `contents.artifacts` is simply the directive that extracts files (`includes`/`excludes`) out of another OCI image into the target image being built — it does not imply a custom OCI `artifactType`. Because `dhi.io/pkg-python:3.14.11-debian12` has a full rootfs and runtime libraries, it is technically a runnable OCI container image (running as `root`, with no default `Cmd`/`Entrypoint`), from which `image/python/debian-12/3.14.yaml` copies only `opt/**`.

#### B. New `dhi.io/pkg-python:3.14.11-0-debian13` — A Non-Runnable `.deb` Transport Image
- **Layers**: 8 `tar+zstd` layers (~42.7 MB compressed on `amd64`, dominated by a single ~42.4 MB `.deb` payload layer).
- **Config (`linux/amd64`)**:
  ```json
  {
    "architecture": "amd64",
    "os": "linux",
    "config": {
      "User": null,
      "Env": [
        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
      ],
      "Entrypoint": null,
      "Cmd": null,
      "WorkingDir": "/"
    },
    "rootfs_layers": 8
  }
  ```
- **Filesystem**: Because `package/deb/main/python/debian-13/3.14.yaml` sets `contents.packages: ['!base-files']`, the image contains **no** `/bin`, `/usr`, `libc`, or installed Python binary — it cannot execute Python. Instead, it acts as a signed OCI **transport container** holding the Debian build outputs under `/debian/deb/`, build context patches under `/opt/docker/context/`, definition YAML under `/opt/docker/def/`, and SPDX SBOMs under `/opt/docker/sbom/`:
  ```text
  debian/deb/libpython-3.14_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-dbgsym_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-dev_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-dev-dbgsym_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-minimal_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-minimal-dbgsym_3.14.11-0_amd64.deb
  debian/deb/libpython-3.14-stdlib_3.14.11-0_amd64.deb
  debian/deb/python-3.14_3.14.11-0_amd64.deb
  debian/deb/python-3.14-dev_3.14.11-0_amd64.deb
  debian/deb/python-3.14-minimal_3.14.11-0_amd64.deb
  debian/deb/python-3.14-minimal-dbgsym_3.14.11-0_amd64.deb
  debian/deb/python-3.14_3.14.11-0_amd64.buildinfo
  debian/deb/python-3.14_3.14.11-0_amd64.changes
  debian/deb/python.tar.xz
  debian/deb/Python-3.14.11.tar.xz.sigstore
  ```
- **How it reaches `dhi.io/python:3.14-debian13`**: Docker's DHI publishing pipeline extracts `/debian/deb/*.deb` from `dhi.io/pkg-python:3.14.11-0-debian13`, indexes and GPG-signs them into `http://dhi.io/deb/debian/main`, and then `image/python/debian-13/3.14.yaml` installs them via `apt`/`dpkg` through `contents.packages` without ever referencing `dhi.io/pkg-python`.

#### Reproducing This Inspection Locally with `crane`
```bash
# Inspect OCI manifest & config
crane manifest --platform linux/amd64 dhi.io/pkg-python:3.14.11-debian12 | jq .
crane config   --platform linux/amd64 dhi.io/pkg-python:3.14.11-debian12 | jq .

crane manifest --platform linux/amd64 dhi.io/pkg-python:3.14.11-0-debian13 | jq .
crane config   --platform linux/amd64 dhi.io/pkg-python:3.14.11-0-debian13 | jq .

# Inspect files inside the Debian 13 transport image (/debian/deb/*.deb)
crane export --platform linux/amd64 dhi.io/pkg-python:3.14.11-0-debian13 - | tar -tf - | grep '^debian/deb/'
```

### 3.4 Side-by-Side Comparison: Legacy vs. New Python 3.14 Package Definitions

| Aspect | Legacy: [`package/python/debian-12/3.14.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/python/debian-12/3.14.yaml) | New: [`package/deb/main/python/debian-13/3.14.yaml`](https://github.com/docker-hardened-images/catalog/blob/main/package/deb/main/python/debian-13/3.14.yaml) |
|---|---|---|
| **Build frontend** | `# syntax=dhi.io/build:2-debian12` | `# syntax=dhi.io/build:2-debian13` |
| **Upstream source & verification** | `Python-3.14.11.tar.xz` + `.sigstore`, offline `cosign/verify-blob@v1` (`hugo@python.org`) | Same (`Python-3.14.11.tar.xz` + `.sigstore`, offline `cosign/verify-blob@v1`) |
| **Output image base (`contents.packages`)** | Installs 21 Debian 12 runtime packages (`base-files`, `ca-certificates`, `libffi8`, `libsqlite3-0`, `zlib1g`, etc.) -> runnable image | Sets `['!base-files']` -> minimal non-runnable transport image holding only `.deb` build outputs + metadata |
| **Build mechanism** | Custom shell `runs:` script calling `./configure && make && make DESTDIR=... install`, followed by `strip@v1` | Debian packaging pipeline (`debhelper`, `dpkg/bump@v1`, `dch -a`, `dpkg/build@v1`) driven by `package/deb/main/python/debian-13/debian/{control.in,rules,*.install.in}` |
| **Install prefix** | `--prefix=/opt/python-3.14.11` (symlinked at `/opt/python`) | `--prefix=/usr` (standard Linux FHS) |
| **Compiler & hardening flags** | `--enable-shared --with-lto`, `LDFLAGS=-Wl,--strip-all`, custom `-rpath='$ORIGIN/../lib'` | `DEB_BUILD_MAINT_OPTIONS=hardening=+all`, `--enable-optimizations`, `--with-lto`, `--enable-shared`, `--with-computed-gotos`, `py_cv_module__hmac=n/a` (forces HMAC through OpenSSL for FIPS compliance) |
| **`pip`, `setuptools`, `wheel` handling** | Downloaded as `.whl` files inside this YAML, manually patched into `Lib/ensurepip/_bundled/`, and compiled with `--with-ensurepip` | **Decoupled**: compiled with `--without-ensurepip --with-wheel-pkg-dir=/usr/share/python-wheels/`; `pip`, `setuptools`, and `wheel` are built by separate `.deb` definitions (`package/deb/main/python3-{pip,setuptools,wheel}/`) |
| **Build output in `dhi.io/pkg-python`** | Installed runtime files under `/opt/python-3.14.11`, `/opt/python` symlink, and `/opt/docker/sbom` | Raw `.deb` archives, `-dbgsym` `.deb`s, `.changes`, `.buildinfo`, `python.tar.xz`, and `.sigstore` under `/debian/deb/` |
| **Subpackage granularity** | Monolithic — one `/opt/python` tree used for both runtime and `-dev` images | Split into 7 binary `.deb`s (`python-3.14`, `python-3.14-minimal`, `python-3.14-dev`, `libpython-3.14`, `libpython-3.14-minimal`, `libpython-3.14-stdlib`, `libpython-3.14-dev`) plus 4 `-dbgsym` `.deb`s |
| **Debian `Provides` / `Conflicts`** | None (invisible to `dpkg`) | Generated dynamically in `debian/control` (`Provides: python3.14 (= ${binary:Version}), dhi-python3`, `Conflicts: python3, python3.14, dhi-python3`, etc.) to satisfy Debian dependencies while preventing collisions with system Python or other DHI Python minors |
| **CVE patch tracking** | Applied from `package/python/patch/` in shell script; no `dpkg` changelog | Applied from `package/deb/main/python/patch/` and recorded per-CVE in `debian/changelog` via `dpkg/bump@v1` + `dch -a` |
| **How `dhi.io/python` consumes it** | Directly copies `opt/**` from digest-pinned `dhi.io/pkg-python:3.14.11-debian12@sha256:...` via `contents.artifacts` | Never references `dhi.io/pkg-python`; installs the published `.deb`s from `http://dhi.io/deb/debian/main` via `contents.packages` |

### 3.5 Practical Implications for `dhictl customization create` & Downstream Builds

1. **Installing DHI custom packages (`package/main/*`)**:
   - On **Debian 13**, custom DHI tools like `uv`, `gosu`, `gh`, and `yq-go` live in `http://dhi.io/deb/debian/main` and can be added directly via `contents.packages`.
   - On **Debian 12**, `http://dhi.io/deb/debian/main` is not configured on the base tag; custom tools that aren't in upstream Debian 12 must be pulled in via `contents.artifacts` (or built in a multi-stage `Dockerfile`).
2. **Interoperability with `apt` / `dpkg` and system libraries**:
   - On **Debian 13**, installing additional `.deb` packages via `contents.packages` integrates cleanly with `dpkg` dependency resolution and standard `/usr` search paths.
   - On **Debian 12**, because Python is in `/opt/python`, overriding `PATH` or `LD_LIBRARY_PATH` carelessly in `environment:` (either in a customization YAML or a downstream `Dockerfile`) can break `python3` or dynamic linking against `libpython` unless `/opt/python/bin` and `/opt/python/lib` are preserved.
3. **`/etc/os-release` detection in scripts & scanners**:
   - Tools checking `ID=` in `/etc/os-release` see `debian` on legacy Debian 12 images, but `dhi` (with `ID_LIKE=debian`) on new Debian 13 images. Any custom scripts or packaging tools should check `ID_LIKE` as well as `ID`.
4. **Choosing a base tag for new customizations**:
   - Prefer **Debian 13** tag definitions (e.g., `python/debian-13/3.14`) for new customizations: you get the unified `dhi.io/deb/debian/main` repository (both `+dhi<N>` security-patched Debian packages and `package/main/` tools), standard FHS layout, and independently patched `python3-pip`/`setuptools`/`wheel` `.deb` packages.

---

## 4. How Packages Work in `dhictl customization create`

In a customization YAML file submitted via `dhictl customization create`, the `contents` section exposes only:

```yaml
contents:
  packages:
    - ...
  artifacts:
    - name: ...
      includes: [...]
      excludes: [...]
```

Notably, customization YAML does **not** expose `contents.repositories` or `contents.keyring`. Instead:
- The DHI build backend **inherits the package repositories** configured on the target base tag definition (e.g., `http://dhi.io/deb/debian/main trixie main` for `python/debian-13/3.14`).
- Packages listed in `contents.packages` are resolved and installed into the image rootfs **at build time by the DHI build engine from outside the container**.
- This means you can add `.deb` packages even to minimal **runtime** DHI images (like `python/debian-13/3.14`) that do **not** contain `apt`, `dpkg`, or `bash` — and the resulting customized image remains free of package managers and shells unless you explicitly add them.

---

## 5. What Packages Can Be Added via `contents.packages`?

### 5.1 Regular Debian Packages (on Debian-Based DHI Images)

List any Debian 13 binary package name available in the base tag's APT repositories:

```yaml
contents:
  packages:
    - libpq5
    - libxml2
    - libxslt1.1
    - sqlite3
    - curl
    - git
    - jq
```

- Check the selected version and repository for each package. The observed Debian 13 frontend gives declared and upstream sources equal priority. A newer upstream version can win even when a `+dhi<N>` build exists. For local builds, `dhio resolve` shows the selection and `--prefer-declared` gives declared repositories precedence.
- Avoid hard-pinning exact versions unless required, so that automatic DHI security rebuilds pick up new `+dhi<N>` CVE patches automatically.
- **Caveat on obscure Debian packages**: `dhi.io/deb/debian/main` is curated rather than a complete copy of all ~65,000 upstream Debian Trixie packages (for example, `cowsay` is not present in `dhi.io/deb/debian/main`). An upstream package absent from `dhi.io/deb/debian/main` can only resolve if the DHI backend enables upstream Debian fallback repos; otherwise the customization build will fail with an unresolved package error.

### 5.2 Custom DHI Packages from `catalog/package/main/*`

Because `package/main/<pkg>/debian-13/` publishes `.deb` packages directly into `http://dhi.io/deb/debian/main`, **you reference them in `contents.packages` in the exact same way as regular Debian packages** — using their binary `.deb` package name:

```yaml
contents:
  packages:
    - uv
    - gosu
    - gh
    - yq-go
```

Requirements to keep in mind:
- The package must have a build for the **same distribution** as the base tag definition (e.g., `debian-13` for `python/debian-13/3.14`, or `alpine-3.23` for an Alpine 3.23 base).
- Use the **binary `.deb` package name** (from `Package:` in `Packages.gz` or `package/main/<pkg>/debian-13/debian/control`), which occasionally differs from the directory or upstream project name (for example, `yq-go` instead of `yq`).

### 5.3 Checking Package Availability in `dhi.io/deb/debian/main`

Because the APT index is publicly readable, you can check whether any Debian or DHI custom package exists for Debian 13 (`trixie`) before running `dhictl customization create`:

```bash
curl -sSL https://dhi.io/deb/debian/main/dists/trixie/main/binary-amd64/Packages.gz \
  | gunzip \
  | awk '/^Package: /{pkg=$2} /^Version: /{ver=$2; print pkg, ver}' \
  | grep -E '^(libpq5|uv|gosu|curl) '
```

---

## 6. What `contents.packages` Cannot Install (and Recommended Alternatives)

| What You Want to Add | Works in `contents.packages`? | Recommended Approach |
|---|---|---|
| Standard Debian runtime libs & CLI tools in `dhi.io/deb/debian/main` (`libpq5`, `curl`, `git`, `jq`, `sqlite3`, ...) | **Yes** | Add package name to `contents.packages`. |
| DHI-native custom `.deb` packages in `catalog/package/main/*/debian-13/` (`uv`, `gosu`, `gh`, `yq-go`, ...) | **Yes** | Add binary `.deb` package name to `contents.packages`. |
| Python packages packaged as Debian `.deb`s in `dhi.io/deb/debian/main` (e.g. `python3-pip`, `python3-cryptography`) | **Yes** | Add `python3-<name>` to `contents.packages`. |
| Arbitrary PyPI / `pip` packages (`fastapi`, `numpy`, `pandas`, internal wheels) | **No** (not OS packages) | **Option A:** Multi-stage `Dockerfile` — build a virtualenv in `dhi.io/python:3.14-debian13-dev` and `COPY --from=build` into your customized `my-org/dhi-python:3.14` runtime image.<br>**Option B:** Package the pre-built `/opt/venv` as an OCI artifact/image and pull it in via `contents.artifacts` (`name`, `includes`, `excludes`). |
| Third-party APT repositories (e.g. PPAs, vendor repos) or custom/internal `.deb` files | **No** (`contents.repositories` is not configurable in customizations) | Package the binaries/files into an OCI artifact and import them via `contents.artifacts`, or layer them in a downstream `Dockerfile`. |
| Cross-distro bulk customization targeting both Debian and Alpine tags | **Only if package names match across all target distros** | Package names differ between distros (e.g. `libpq5` on Debian vs. `libpq` on Alpine). Split bulk customizations per distro when package names differ. |
