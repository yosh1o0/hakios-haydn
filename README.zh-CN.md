# Redmi K40 Pro+（haydn，SM8350）移植进度 — 2026-12-19

[English](README.md) | **简体中文**

设备：Redmi K40 Pro+（`haydn`，骁龙 888 / SM8350），bootloader 已解锁。
方法：只用 fastboot RAM boot（`loader_return_after`），**不刷任何分区**
（logdump 分区会被清空/写入以便回读日志，并留有备份）。每次运行后手机都回到安卓。

## 状态：干净启动到 launchd/shell，8 核全起，多数板级驱动已验证

已在真机上验证可用（日志 / 设备上实测）：

- [x] 启动链：OpenDuet → loader → 内核 → APFS 根分区挂载 → `bsd_init: done`
      → `/sbin/launchd` → shell 提示符
- [x] SMP：8 核全起（PSCI CPU_ON），小核 parked
- [x] cpufreq（EPSS）：group0 1804 MHz、group1 2419 MHz、group2（prime）2841 MHz
- [x] thermal：TSENS 读数正常（约 36–43 °C），`thermal=2` 限频待命（trip 70 °C）
- [x] 触摸：FocalTech FT3658U（ID 0x5652，固件 0x1d），1080x2400，125 Hz 轮询，
      down/move/up 记录送达 `input`
- [x] 按键（PMIC）：音量上/下已验证（各按 18 次，SPMI 0 失败）；
      电源键还没记录到
- [x] RTC：PMK8350 RTC 可读，日历偏移正常
- [x] 闪光灯：channel 1 @ 130 mA，亮满 5 秒，设备上实测亮起
- [x] DDR 带宽投票（RPMh MC0/SH0），退出时投票交还 loader
- [x] 背光（DCS）：面板亮度命令送达，退出时自动恢复
- [x] ADSP + 电池：ADSP 固件加载成功（TrustZone 接受签名），GLINK/QRTR/APR
      起来，battmgr 读数 49 %、3.90 V、32 °C、USB 在线 —— 与安卓对得上
- [x] 显示扫描（`display-scan`，`fb_scan=1`）：面板 readout 计数器通了 ——
      每 16482 µs 刷新一次、读出 8600 µs，帧在两次读出之间送面板
      （之前是 "no readout counters on this board"）

- [x] GPU 探针（`gpu-a660`，`adreno=9 adreno_skip=32`）：Adreno 660 板级数据补齐，
      step 1–4、6–9 通 —— CX 电源域打开、GMU 计数器 19.2 MHz 在走
      （"THE GPU BLOCK IS ALIVE"）、GPU SMMU ID 可读（6 stream / 7 context）、
      SMMU translation context 0 寄存器可读（cb0 sctlr=0x8320308、tcr=0x60014000、
      fsr=0 无 fault）。
      step 5 频率计数器校准在 SM8350 上对不上（cxo 测出 600 MHz，gcc debug mux
      选值待查），故跳过；GMU 固件/zap/3D core（step 10+）未开始。
      马达确认是 PM8350B 的 hv-haptics（SPMI），不是树里的 AW86927，无现成驱动

未通 / 已知缺口：

- [ ] 经 UEFI charger 协议读电池：OpenDuet 里 `EFI_NOT_FOUND` —— haydn 的电池
      是 ADSP 上的 PMIC GLINK（现已走上面的 ADSP 路径打通）
- [ ] GENI SPI 触摸：写 GENI_FORCE_DEFAULT / 串行时钟会让手机重置
      （疑似 CX 电源域没投票）；改用 GPIO bitbang SPI 6 MHz 可用
- [ ] 电源键按下还没验证
- [ ] 扬声器：双 Cirrus CS35L41（I2C 0x40/0x41，qupv3 se0）—— 树里只有
      AW88261 扬声器驱动，需要新写 CS35L41 驱动
- [ ] 传感器（ADSP 上的 SSC）：FastRPC attach 到 sensors domain 每次都被
      REFUSED（-2147482112），无 service 400 —— 不是时序问题
- [ ] 麦克风 / wifi / 蓝牙 / 相机 / 基带：未开始

## 沿途发现并修掉的 bug（patch 已提交到本仓库 [`patches/`](patches/README.md)，尚未向上游提 PR）

1. **recount zone 越界（内核 panic）** — `osfmk/kern/recount.c`：
   `_recount_cpu_kind_count` 用了 `popcount(cpu_kind_bits)`。单效率核拓扑下
   （`cpus=1`，bits=0b10）zone 元素只放 1 个 track，但 `recount_topo_index`
   返回的是原始 kind 枚举（EFFICIENCY=1），于是每次更新都把 `tracks[1]` 写进
   相邻的 zone 元素 → `zalloc_uaf_panic: element modified after free`。
   修复：count = 最高 kind 位 + 1（`32 - __builtin_clz(cpu_kind_bits)`）。
   修后干净启动，panic 检查恢复，DIAG 计数 0。

2. **日志回读 / OpenDuet 无 BlockIO** — `arch/arm64/boot/src/logstore.c`：
   haydn 上的 OpenDuet 根本不发布 BlockIO handle（也没有 PartitionInfo），
   所以 `logdump` 一直是零。ConnectController-all 也没用。绕法：loader 里
   原生写 UFS（控制器 0x1d84000，自建 transfer list），带安全检查 —— 先读
   GPT，要求 LUN4 `logdump` 分区的名称 + 唯一 GUID + LBA 范围完全对上才写，
   写入上限 = 分区大小，SYNCHRONIZE CACHE + 回读比对。注意 haydn 有**两个**
   `logdump` 分区（LUN0 和 LUN4）；`/dev/block/by-name/logdump` 是 LUN4。

3. **TLMM 地址被 LPI pinctrl 覆盖** — `tools/devicetree.py`：
   `qcom,lpi-pinctrl` 也匹配 pinctrl 正则，且在设备树里出现得更晚，把主
   TLMM 地址（0xf100000）覆盖成了音频 LPI 的（0x033c0000）→ 首次访问 GPIO
   就 SError。修复：排除 `qcom,lpi-pinctrl` 和 `qcom,msm-cdc-pinctrl`
   覆盖主 TLMM。

4. **触摸 bitbang 兜底** — `drivers/board/fts.c`：加了 `fts_bitbang=1`
   （GPIO SPI，跳过 GENI 初始化）、`fts_stage=N` 分阶段诊断，以及
   `analog_enable` GPIO 支持（haydn 触摸模拟供电是 GPIO132 使能的固定稳压器，
   与面板共用 —— 关机时不能拉低）。
   引脚：MISO gpio48、MOSI gpio49、CLK gpio50、CS gpio51、reset gpio22、IRQ gpio23。

5. **闪光灯通道是板级数据** — `drivers/board/torch.c`、`board.h`、
   `tools/boards.py`：驱动写死 channel 0 @ 125 mA；haydn 安卓手电是
   channel 1 @ 130 mA（单开对称对的一半会报 status 0x49 故障、不 ramp-up）。
   加了可选的 `channel` / `current_ma` 板级字段（缺省保持参考机行为）。

6. **ADSP mdt hash 段对齐** — `drivers/board/mdt.h`：haydn 的 `adsp.mdt`
   hash 段 ELF offset 页对齐（0x1000）到表尾之后；原检查要求 offset 恰等于
   表尾。放宽为 offset ≥ 表尾且表尾 + hash 长度 = 文件大小。另外：ADSP 内存
   base 必须覆盖实际段跨度（0x87300000 + 0x3900000），不能用 DT 预留区的 base。

目前已提交的 diff：hakios-xnu-kernel 11 个文件（+476/−55），加上 xnu 树里 1 个文件
的 recount 修复。haydn 的 `board.dts`/`soc.dtsi` 在上游被 gitignore，副本在 [`device/haydn/`](device/haydn/)。

## 下一步

- 扬声器（先核功放型号）、麦克风、ADSP 上的传感器
- 电源键验证
- GENI SPI / CX 电源域（可选；bitbang 已可用）
- 把上面已提交的 patch 向上游提 PR / 设备仓库

如有需要，乐意把其中任何一项拆成 PR。

## 本仓库文件

- [`patches/`](patches/README.md) — 两份已提交的补丁（xnu recount 修复；
  hakios-xnu-kernel haydn bring-up，11 个文件）
- [`device/haydn/`](device/haydn/) — `board.dts`、`soc.dtsi`、设备 README
  （上游被 gitignore，复制到这里）
- [`logs/`](logs/README.md) — 上面每项验证对应的启动日志

## 引用

- 内核 / 驱动：<https://github.com/oosexgang/hakios-xnu-kernel>
- 引导链 / OpenCore 打包：<https://github.com/oosexgang/xnu-opencore>
- 移植指南：<https://hackios-web.vercel.app/zh/guide/your-device>
