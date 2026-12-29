**English** | [简体中文](README.zh-CN.md)

# PaeoniaOS/ohos-kernel-drivers

Cross-silicon OpenHarmony / HarmonyOS Linux kernel drivers, patch series, and LTS Kconfig fragments (`GPL-2.0-only`). PaeoniaOS is not a standalone OS distribution; this repository contains source code, patches, and Kconfig fragments only (zero binaries), and commits require DCO 1.1 (`git commit -s`). See [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

## Layout

| Directory | Contents |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/) | OpenHarmony `accesstokenid` patch series and Kbuild glue for Linux 5.10 / 6.6 / 6.12 / 6.18. |
| [`ashmem/`](ashmem/) | `ashmem` compatibility patches and out-of-tree Kbuild sources for GKI 6.x kernels. |
| [`ion-compat/`](ion-compat/) | `ion-compat` DMA-BUF bridge sources and UAPI headers for legacy OHOS display/media stacks. |
| [`configs/`](configs/) | Versioned Linux Kconfig fragments (`5.10/`, `6.6/`, `6.12/`, `6.18/`). |

## Workflow

- Open a [Shared Module RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) before adding a new cross-silicon driver or backport.
- Per-SoC repos under `PaeoniaOS-Devices/*-kernel` consume drivers and Kconfigs from here rather than maintaining diverging copies.
- Maintainers submit their own patches directly with original Git authorship and `Signed-off-by` intact.

## License

[GPL-2.0-only](LICENSE). Add `SPDX-License-Identifier: GPL-2.0-only` to every new C and header file.
