# AGENTS.md - PaeoniaOS/ohos-kernel-drivers

## 1. Identity & Real Status
- **Status: RFC / Directory Scaffold (No Source Code Yet) [SCAFFOLD_ONLY]**
- **Repository**: `PaeoniaOS/ohos-kernel-drivers` (planned cross-silicon shared pool for OpenHarmony Linux kernel drivers, patch series, and multi-LTS Kconfig fragments).
- **Project scope**: PaeoniaOS is **not a standalone OS**; once code lands, this repo holds `GPL-2.0-only` kernel sources, `.patch` series, and Kconfig fragments only (zero binaries).

## 2. Directory Ownership & Key Symbols
- `accesstokenid/`: Planned OpenHarmony `accesstokenid` patches and Kbuild glue for Linux `5.10`/`6.6`/`6.12`/`6.18` (currently bilingual `README*.md` only).
- `ashmem/`: Planned `ashmem` compatibility patches and out-of-tree Kbuild sources (currently `README*.md` only).
- `ion-compat/`: Planned `ion-compat` DMA-BUF bridge sources and UAPI headers (currently `README*.md` only).
- `configs/`: Planned versioned Linux LTS Kconfig fragments under `configs/{5.10,6.6,6.12,6.18}/` (currently `README*.md` only).
- `.github/workflows/ci.yml`: Shared hygiene gate + Python/Shell syntax checker.

## 3. Clean-Container Verified Commands & CI Boundary
- `python3 -c "import os, py_compile, subprocess; ..."`: Checks syntax of any `.py` and `.sh` files present (currently 0 code files; prints `SYNTAX_CHECK_PASS`).
- **CI verifies**: Reusable org hygiene & DCO 1.1 gate, Markdown table column balance, and `.py`/`.sh` syntax checks.
- **CI does NOT verify**: Linux kernel compilation, Kbuild / Kconfig resolution, `.ko` ABI/KMI/KCFI checks (use `PaeoniaOS/gki-sdk`), or on-device kernel boot.

## 4. Hard Invariants
- **DCO 1.1**: Every non-merge commit requires `Signed-off-by:` (`git commit -s`).
- **SPDX firewall**: Strictly `GPL-2.0-only` (`SPDX-License-Identifier: GPL-2.0-only` on every new `.c`/`.h` file); physically separated from `Apache-2.0` userland (`core`, `*-bsp`, `recovery`) across the Linux UAPI boundary (`Linux-syscall-note`).
- **Cross-repo sync**: Keep `README.md`, `README.zh-CN.md`, `PaeoniaOS/PaeoniaOS/manifests/components.toml`, and `PaeoniaOS/docs` aligned whenever status moves beyond `[SCAFFOLD_ONLY]`.
- **Zero-blob & hygiene**: Zero `.ko`/`.dtb`/`.dtbo`/binary artifacts, zero private-repo clickable 404 URLs, zero personal `/home/<user>/` paths, zero middle dots (`U+00B7`/`U+30FB`).

## 5. Anti-Hallucination & Known Limits
- Do **not** claim compilable `.c`/`.h` drivers, `.patch` series, or `.config` fragments exist in this repository yet.
- Per-SoC kernel patches and board overlays belong in `PaeoniaOS-Devices/*-kernel`; open a Shared Module RFC in `PaeoniaOS/.github` before adding a shared driver.
- Remove the `[SCAFFOLD_ONLY]` banner only after real kernel sources/patches and host compilation or patch-apply checks land in CI.

## 6. PR Discipline
- Keep PRs in `Draft` until CI hygiene/syntax checks pass and bilingual `README*.md` files are updated.
- Never write bare GitHub user handles or org-team mentions in commits, PR bodies, or docs.
- Preserve Scheme 1 single-maintainer `.github/CODEOWNERS`; never switch it to an org-team entry.
