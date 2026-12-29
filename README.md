**English** | [简体中文](README.zh-CN.md)

# PaeoniaOS / ohos-kernel-drivers

**Cross-Silicon OpenHarmony / HarmonyOS Linux Kernel Drivers, Patches & Kconfig Fragments (`GPL-2.0-only`)**

> **Community Positioning & Compliance**: **Bringing HarmonyOS to more devices.** PaeoniaOS is an open-source community porting HarmonyOS and OpenHarmony to non-native hardware (not a standalone operating system). This public repository contains pure source code, patches, and Kconfig fragments only (zero binaries); commits require DCO 1.1 sign-off (`git commit -s`). See [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

---

## Directory Layout

| Directory | Purpose |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/) | Cross-silicon OpenHarmony `accesstokenid` kernel patch series and Kbuild glue across Linux 5.10 / 6.6 / 6.12 / 6.18. |
| [`ashmem/`](ashmem/) | Cross-silicon `ashmem` compatibility patches and out-of-tree Kbuild sources for modern GKI kernels. |
| [`ion-compat/`](ion-compat/) | Shared `ion-compat` DMA-BUF bridge sources and UAPI headers for legacy OHOS display/media stacks. |
| [`configs/`](configs/) | Versioned Linux Kconfig fragments organized by LTS branch (`5.10/`, `6.6/`, `6.12/`, `6.18/`). |

## Collaboration & Zero Duplication

- File a quick [Shared Module Claim / RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) before implementing a new cross-silicon kernel module or backport.
- Silicon kernel repos under `PaeoniaOS-Devices/*-kernel` should consume or reference shared drivers here instead of maintaining diverging copies.
- External maintainers migrate their own patches autonomously with original Git authorship and `Signed-off-by` intact.

## License

Licensed under the [GNU General Public License v2.0 only](LICENSE) (`GPL-2.0-only`). Every new C/header file must include `SPDX-License-Identifier: GPL-2.0-only`.
