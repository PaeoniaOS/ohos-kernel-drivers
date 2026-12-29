[English](README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="68" height="68" alt="PaeoniaOS 标志" />
</p>

<h1 align="center">PaeoniaOS/ohos-kernel-drivers</h1>

<p align="center">
  跨芯片平台共享的 OpenHarmony 与 HarmonyOS Linux 内核驱动、补丁序列与多版本 LTS Kconfig 片段
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS/ohos-kernel-drivers/actions/workflows/ci.yml"><img alt="CI 状态" src="https://github.com/PaeoniaOS/ohos-kernel-drivers/actions/workflows/ci.yml/badge.svg" /></a>
  <img alt="状态：RFC 与目录骨架（源码待合入）" src="https://img.shields.io/badge/%E7%8A%B6%E6%80%81-RFC%20%E4%B8%8E%E7%9B%AE%E5%BD%95%E9%AA%A8%E6%9E%B6-D97706" />
  <a href="LICENSE"><img alt="许可证：GPL-2.0-only" src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-GPL--2.0--only-D97706" /></a>
  <a href="https://paeoniaos.com/zh/architecture/overview"><img alt="文档站" src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="https://paeoniaos.com/zh/architecture/overview">系统架构</a> |
  <a href="https://github.com/PaeoniaOS/PaeoniaOS">旗舰主仓</a> |
  <a href="https://github.com/PaeoniaOS/gki-sdk">GKI 校验工具</a> |
  <a href="https://github.com/PaeoniaOS-Devices">PaeoniaOS-Devices</a>
</p>

> [!IMPORTANT]
> **状态：RFC 与目录骨架（源码待合入）。**
> 本仓库目前仅包含规划目录结构与 RFC 说明文档，**尚未合入可编译的 `.c`/`.h` 源码、`.patch` 补丁或 `.config` 片段**；当前 CI 仅执行文档与仓库卫生校验，不执行内核编译。

> [!NOTE]
> PaeoniaOS **并非独立操作系统**或发行版，不开发新操作系统。后续合入源码后，本仓库将仅收录 `GPL-2.0-only` 纯源码、内核补丁与配置片段（零二进制），与 `Apache-2.0` 用户态仓库通过 Linux UAPI 边界物理隔离，详见 [`PaeoniaOS/.github/LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

## 在双组织生态中的位置

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-zh-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/ecosystem-map-zh-light.svg" alt="PaeoniaOS 双组织生态拓扑图" width="100%" />
  </picture>
</p>

## 目录结构

| 目录 | 内容 |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/README.zh-CN.md) | 面向 Linux `5.10` / `6.6` / `6.12` / `6.18` 的 OpenHarmony `accesstokenid` 补丁序列与 Kbuild 适配。 |
| [`ashmem/`](ashmem/README.zh-CN.md) | 面向新版 GKI 6.x 内核的 `ashmem` 兼容补丁与树外模块源码。 |
| [`ion-compat/`](ion-compat/README.zh-CN.md) | 面向旧版 OHOS 显示与多媒体栈的 `ion-compat` DMA-BUF 桥接源码与 UAPI 头文件。 |
| [`configs/`](configs/README.zh-CN.md) | 按 Linux LTS 分版本维护的 Kconfig 片段，涵盖 `5.10/`、`6.6/`、`6.12/` 与 `6.18/`。 |

## 协作方式

> [!TIP]
> `PaeoniaOS-Devices/*-kernel` 各芯片内核仓统一引用本仓库驱动与配置，避免在单芯片仓各自维护分叉副本。

- 新增跨芯片平台内核驱动或向后移植前，请先提交 [公共模块认领 RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml)。
- 新增 C 源码与头文件顶部须标注 `SPDX-License-Identifier: GPL-2.0-only`。
- 全部提交须附带 DCO 1.1 签名（`git commit -s`），完整保留原作者 Git 署名。

## 参考资料与致谢

- [Linux Kernel Archives](https://www.kernel.org/)、[Linux Kernel 官方文档](https://docs.kernel.org/) 与 [`Linux-syscall-note` SPDX 豁免](https://spdx.org/licenses/Linux-syscall-note.html)（`GPL-2.0-only`）
- [OpenHarmony `kernel_linux_6.6`](https://gitcode.com/openharmony/kernel_linux_6.6)（`GPL-2.0-only`）与 [OpenHarmony 官方代码仓（GitCode）](https://gitcode.com/openharmony)（`Apache-2.0`）
- [Android Binder IPC 概览](https://source.android.com/docs/core/architecture/hidl/binder-ipc)（`Apache-2.0`）
- [Linux DMA-BUF 文档](https://docs.kernel.org/driver-api/dma-buf.html) 与 [Linux EROFS 文档](https://docs.kernel.org/filesystems/erofs.html)
- 完整 52 条上游参考资料目录：[paeoniaos.com/zh/community/references](https://paeoniaos.com/zh/community/references)

## 开源协议

遵循 [GPL-2.0-only](LICENSE) 开源。独立开源项目，与任何芯片或设备厂商无隶属关系。
