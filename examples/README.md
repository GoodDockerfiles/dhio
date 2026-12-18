# dhio examples

Run the commands in the linked guides from the dhio repository root. All referenced recipes, descriptors and context scripts for these examples are included. Initial builds can still download base images, packages and other inputs.

| Example | Files | Instructions |
|---|---|---|
| Python 3.14 | [Debian 12 and 13 runtimes and Debian 13 development image](docker-hardened-images/python/) | [Build Python images](../_DHIO_CLI_USAGE.md#51-build-python-314-on-debian-12-and-debian-13) |
| Python mixins | [DHI application](docker-hardened-images/python/app.yaml) and [dhictl customization](docker-hardened-images/python/changes.yaml) | [Compose and extend an image](../README.md#compose-and-extend-an-image) |
| Claude Code 2.1.351 | [DHI image, Kit, replacements and clipboard bridge recipe](docker-hardened-images/claude/) | [Build from the DHI catalog pair](../_claude_sandbox_kit_image.md#6-build-the-catalog-kit-with-dhio) |
| Claude Code 2.1.316 | [Sandbox Kit example and native content mixin](sandbox-kit-spec/claude/) | [Build on the sandbox template](../_DHIO_CLI_USAGE.md#59-build-the-standalone-claude-sandbox-kit) |
| Smaller Sandbox Kits | [Hello](sandbox-kit-spec/hello/), [MOTD](sandbox-kit-spec/motd/), [Shared Cache](sandbox-kit-spec/shared-cache/) | [Build Sandbox Kits](../README.md#build-sandbox-kits) |
| File-only package | [Greeting](greeting-package.yaml) | [Build and install offline](../_dhio_package_build.md#try-both-installation-methods-offline) |

## Sources

- The Python image definitions come from [DHI catalog b8975b1](https://github.com/docker-hardened-images/catalog/tree/b8975b1e44ff452dcc5f905acdb47d5ce7e0b472/image/python). The two mixins are dhio examples.
- The [Claude image](https://github.com/docker-hardened-images/catalog/blob/d704bcd1fa22e5741de6c73108c7467bff442750/image/claude/debian-13/claude-dev.yaml) and [Claude Kit](https://github.com/docker-hardened-images/catalog/blob/d704bcd1fa22e5741de6c73108c7467bff442750/kit/claude/debian-13/claude-dev.yaml) come from DHI catalog d704bcd. Both upstream files are named `claude-dev.yaml`. Their local names distinguish the image from the descriptor. See the [DHI license notice](../pkg/dhio/assets/license.txt). The replacements and clipboard bridge package recipe are dhio additions.
- The Sandbox Kit descriptors, Dockerfiles and scripts come from [sandbox-kit-spec 84b6ea2](https://github.com/docker/sandbox-kit-spec/tree/84b6ea2ff141fbb6cf8352f290df7cb98abfee75/examples). See [LICENSE](../internal/sandboxkit/LICENSE) and [NOTICE](../internal/sandboxkit/NOTICE). The native `claude-content.yaml` mixin is a dhio addition.
