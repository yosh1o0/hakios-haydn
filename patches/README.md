# Patches / 补丁

Fixes from the 2026-12-19 haydn bring-up, committed in this repository
(not yet sent upstream as PRs).
2026-12-19 haydn bring-up 的修复，patch 已提交到本仓库（尚未向上游提 PR）。

| Patch | Applies to / 适用于 | What / 内容 |
| --- | --- | --- |
| [0001-xnu-recount-cpu-kind-count.patch](0001-xnu-recount-cpu-kind-count.patch) | xnu tree (`osfmk/kern/recount.c`) | recount zone overflow: `_recount_cpu_kind_count` popcount → highest kind bit + 1. Fixes `zalloc_uaf_panic: element modified after free` on single-efficiency-CPU topology. / recount zone 越界修复 |
| [0002-hakios-xnu-kernel-haydn-bringup.patch](0002-hakios-xnu-kernel-haydn-bringup.patch) | [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel) (11 files, +476/−55) | Native-UFS log return (no BlockIO in OpenDuet), TLMM/LPI-pinctrl fix in `tools/devicetree.py`, FT3658U GPIO-bitbang touch + `analog_enable`, torch `channel`/`current_ma` board data, ADSP mdt hash-segment padding. / 原生 UFS 日志回写、TLMM 修复、触摸 bitbang、手电通道板级数据、ADSP mdt 对齐 |

Apply with `git apply` in the respective tree. Device description files are in
[`../device/haydn/`](../device/haydn/); boot logs proving each step are in
[`../logs/`](../logs/).
