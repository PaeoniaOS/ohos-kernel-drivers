[English](README.md) | **简体中文**

# PaeoniaOS/ohos-kernel-drivers

跨芯片 OpenHarmony / HarmonyOS Linux 内核驱动、补丁序列与多版本 LTS Kconfig 片段（`GPL-2.0-only`）。PaeoniaOS 不是独立操作系统或发行版；本仓仅含源码、补丁与配置片段（零二进制），提交须带 DCO 1.1 签名（`git commit -s`），详见 [`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

## 目录

| 目录 | 内容 |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/README.zh-CN.md) | 面向 Linux 5.10 / 6.6 / 6.12 / 6.18 的 OpenHarmony `accesstokenid` 补丁序列与 Kbuild 胶水。 |
| [`ashmem/`](ashmem/README.zh-CN.md) | 面向新版 GKI 内核的 `ashmem` 兼容补丁与树外模块源码。 |
| [`ion-compat/`](ion-compat/README.zh-CN.md) | 面向早期 OHOS 显示/多媒体栈的 `ion-compat` DMA-BUF 桥接源码与 UAPI 头文件。 |
| [`configs/`](configs/README.zh-CN.md) | 按 Linux LTS 分版本维护的 Kconfig 片段（`5.10/`、`6.6/`、`6.12/`、`6.18/`）。 |

## 协作方式

- 新增跨芯片内核驱动或向后移植前，先提一个 [公共模块认领 RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml)。
- `PaeoniaOS-Devices/*-kernel` 芯片仓直接引用本仓驱动和配置，不各自维护分叉副本。
- 维护者按自身节奏提交并保留原始 Git 署名与 `Signed-off-by`。

## 协议

[GPL-2.0-only](LICENSE)。新增 C 与头文件顶部须标明 `SPDX-License-Identifier: GPL-2.0-only`。
