**English** | [简体中文](README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="68" height="68" alt="PaeoniaOS Emblem" />
</p>

<h1 align="center">PaeoniaOS/ohos-kernel-drivers</h1>

<p align="center">
  Cross-silicon OpenHarmony &amp; HarmonyOS Linux kernel drivers, patch series, and multi-LTS Kconfig fragments
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS/ohos-kernel-drivers/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/PaeoniaOS/ohos-kernel-drivers/actions/workflows/ci.yml/badge.svg" /></a>
  <img alt="Status: RFC / Directory Scaffold" src="https://img.shields.io/badge/Status-RFC%20%2F%20Directory%20Scaffold-D97706" />
  <a href="LICENSE"><img alt="License: GPL-2.0-only" src="https://img.shields.io/badge/License-GPL--2.0--only-D97706" /></a>
  <a href="https://paeoniaos.com/architecture/overview"><img alt="Docs" src="https://img.shields.io/badge/Docs-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="https://paeoniaos.com/architecture/overview">Architecture</a> |
  <a href="https://github.com/PaeoniaOS/PaeoniaOS">Hub Repo</a> |
  <a href="https://github.com/PaeoniaOS/gki-sdk">GKI SDK</a> |
  <a href="https://github.com/PaeoniaOS-Devices">PaeoniaOS-Devices</a>
</p>

> [!IMPORTANT]
> **Status: RFC / Directory Scaffold (No Source Code Yet).**
> This repository currently defines the planned directory layout and RFC documentation only. It contains **no compilable `.c`/`.h` sources, `.patch` series, or `.config` fragments yet**, and current CI runs documentation and repository hygiene checks only (zero kernel compilation).

> [!NOTE]
> PaeoniaOS is **not a standalone operating system** or distribution. Once code lands, this repository will hold `GPL-2.0-only` source code, patch series, and Kconfig fragments only (zero binaries), separated physically from `Apache-2.0` userland across the Linux UAPI boundary. See [`PaeoniaOS/.github/LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

## Role in the PaeoniaOS Ecosystem

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-light.svg" alt="PaeoniaOS Dual-Organization Ecosystem" width="100%" />
  </picture>
</p>

## Directory Layout

| Directory | Contents |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/) | OpenHarmony `accesstokenid` patch series and Kbuild glue for Linux `5.10` / `6.6` / `6.12` / `6.18`. |
| [`ashmem/`](ashmem/) | `ashmem` compatibility patches and out-of-tree Kbuild sources for GKI 6.x kernels. |
| [`ion-compat/`](ion-compat/) | `ion-compat` DMA-BUF bridge sources and UAPI headers for legacy OHOS display and media stacks. |
| [`configs/`](configs/) | Versioned Linux LTS Kconfig fragments across `5.10/`, `6.6/`, `6.12/`, and `6.18/`. |

## Contribution Workflow

> [!TIP]
> Per-SoC repositories under `PaeoniaOS-Devices/*-kernel` consume shared drivers and Kconfig fragments from here rather than keeping diverging per-chip copies.

- Open a [Shared Module RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) before adding a new cross-silicon driver or kernel backport.
- Add `SPDX-License-Identifier: GPL-2.0-only` at the top of every new C source and header file.
- Sign every commit with DCO 1.1 (`git commit -s`) and preserve original Git authorship.

## References & Credits

- [Linux Kernel Archives](https://www.kernel.org/), [Linux Kernel Documentation](https://docs.kernel.org/), & [`Linux-syscall-note` SPDX](https://spdx.org/licenses/Linux-syscall-note.html) (`GPL-2.0-only`)
- [OpenHarmony `kernel_linux_6.6`](https://gitcode.com/openharmony/kernel_linux_6.6) (`GPL-2.0-only`) & [OpenHarmony Code (GitCode)](https://gitcode.com/openharmony) (`Apache-2.0`)
- [Android Binder IPC Overview](https://source.android.com/docs/core/architecture/hidl/binder-ipc) (`Apache-2.0`)
- [Linux DMA-BUF Docs](https://docs.kernel.org/driver-api/dma-buf.html) & [Linux EROFS Docs](https://docs.kernel.org/filesystems/erofs.html)
- Full upstream reference catalog: [paeoniaos.com/community/references](https://paeoniaos.com/community/references)

## License

Licensed under [GPL-2.0-only](LICENSE). Independent open-source project, unaffiliated with any silicon or device vendor.
