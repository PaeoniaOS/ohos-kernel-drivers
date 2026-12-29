[English](README.md) | **简体中文**

# PaeoniaOS / ohos-kernel-drivers

**跨芯片通用 OpenHarmony / HarmonyOS Linux 内核驱动、补丁栈与 Kconfig 片段仓（`GPL-2.0-only`）**

> **社区定位与合规说明**：**把鸿蒙带到更多设备。** PaeoniaOS 是将 HarmonyOS 与 OpenHarmony 移植到非原生硬件的开源社区（并非独立操作系统）。本公开仓库仅接收纯源码、补丁与配置片段（零二进制），提交强制要求 DCO 1.1 签署（`git commit -s`），详见 [`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 目录导航

| 目录 | 职责范围 |
| :--- | :--- |
| [`accesstokenid/`](accesstokenid/README.zh-CN.md) | 跨芯片通用的 OpenHarmony `accesstokenid` 内核补丁栈与多版本 Kbuild 适配。 |
| [`ashmem/`](ashmem/README.zh-CN.md) | 面向新版 GKI 内核的跨芯片 `ashmem` 兼容补丁与树外模块源码。 |
| [`ion-compat/`](ion-compat/README.zh-CN.md) | 面向早期 OHOS 显示/多媒体栈的通用 `ion-compat` DMA-BUF 桥接源码与 UAPI 头文件。 |
| [`configs/`](configs/README.zh-CN.md) | 按 Linux LTS 主线分版本维护的通用 Kconfig 片段（`5.10/`、`6.6/`、`6.12/`、`6.18/`）。 |

## 协同与防重复约定

- 新增跨芯片内核驱动或向后移植前，建议先提交 [跨芯片公共模块认领防撞卡](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml)。
- `PaeoniaOS-Devices/*-kernel` 芯片仓应直接引用本仓公共补丁与配置，避免多芯片各自维护漂移副本。
- 外部开发者按自身节奏自主提交并完整保留原始署名与 `Signed-off-by`。

## 开源许可

采用 [GNU General Public License v2.0 only](LICENSE)（`GPL-2.0-only`）发布，所有新增 C/头文件顶部须标注 `SPDX-License-Identifier: GPL-2.0-only`。
