# Redmi K40 Pro+ (haydn, SM8350) bring-up progress — 2026-12-19

**English** | [简体中文](README.zh-CN.md)

Device: Redmi K40 Pro+ (`haydn`, Snapdragon 888 / SM8350), bootloader unlocked.
Method: RAM-boot only via fastboot (`loader_return_after`), **no partition flashed**
(logdump partition is cleared/written for log return, with backup). Phone returns
to Android after every run.

## Status: boots clean to launchd/shell, 8 cores, most board drivers verified

Verified working on hardware (seen in logs / on device):

- [x] Boot chain: OpenDuet → loader → kernel → APFS root mount → `bsd_init: done`
      → `/sbin/launchd` → shell prompt
- [x] SMP: all 8 cores up (PSCI CPU_ON), little cores parked
- [x] cpufreq (EPSS): group0 1804 MHz, group1 2419 MHz, group2 (prime) 2841 MHz
- [x] thermal: TSENS reads sane (~36–43 °C), `thermal=2` limiting armed (trip 70 °C)
- [x] Touch: FocalTech FT3658U (ID 0x5652, fw 0x1d), 1080x2400, 125 Hz polling,
      down/move/up records delivered to `input`
- [x] Buttons (PMIC): volume up/down verified (18 presses each, 0 SPMI failures);
      power button not yet recorded
- [x] RTC: PMK8350 RTC reads, calendar offset sane
- [x] Torch: flash LED on channel 1 @ 130 mA, full 5 s, seen lit on device
- [x] DDR bandwidth vote (RPMh MC0/SH0), vote handed back to loader on exit
- [x] Backlight (DCS): panel brightness command delivered, restored on exit
- [x] ADSP + battery: ADSP firmware loaded (TrustZone accepts signature), GLINK/QRTR/APR
      up, battmgr reads 49 %, 3.90 V, 32 °C, USB online — matches Android
- [x] Display scan (`display-scan`, `fb_scan=1`): panel readout counters live —
      a refresh every 16482 µs, read out in 8600 µs; frames go to the panel
      between its readouts (before: "no readout counters on this board")
- [x] GPU probe (`gpu-a660`, `adreno=9 adreno_skip=32`): Adreno 660 board data
      filled in, steps 1–4 and 6–9 pass — CX power domain on, GMU counter
      counting at 19.2 MHz ("THE GPU BLOCK IS ALIVE"), GPU SMMU IDs readable
      (6 streams / 7 contexts), SMMU translation context 0 registers readable
      (cb0 sctlr=0x8320308, tcr=0x60014000, fsr=0, no fault). Step 5 frequency
      counter calibration does not match on SM8350 (cxo measured 600 MHz; gcc
      debug mux selection TBD), so it is skipped; GMU firmware/zap/3D core
      (step 10+) not started. Haptic motor confirmed PM8350B hv-haptics (SPMI),
      not the tree's AW86927 — no existing driver

Not yet / known gaps:

- [ ] Battery via UEFI charger protocol: `EFI_NOT_FOUND` in OpenDuet — haydn battery
      is PMIC GLINK over ADSP (now working via ADSP path above)
- [ ] Touch over GENI SPI: writing GENI_FORCE_DEFAULT / serial clock resets the phone
      (suspected CX power domain not voted); GPIO bitbang SPI at 6 MHz works instead
- [ ] Power button press not yet verified
- [ ] Speaker: dual Cirrus CS35L41 (I2C 0x40/0x41 on qupv3 se0) — the tree only
      has an AW88261 speaker driver, so this needs a new CS35L41 driver
- [ ] Sensors (SSC on ADSP): FastRPC attach to the sensors' domain REFUSED
      (-2147482112) on every attempt; no service 400 — not a timing issue
- [ ] Mic / wifi / bt / camera / modem: not started

## Bugs found & fixed along the way (patches committed in [`patches/`](patches/README.md); not yet sent upstream as PRs)

1. **recount zone overflow (kernel panic)** — `osfmk/kern/recount.c`:
   `_recount_cpu_kind_count` used `popcount(cpu_kind_bits)`. With a single
   efficiency CPU topology (`cpus=1`, bits=0b10) the zone element held 1 track,
   but `recount_topo_index` returns the raw kind enum (EFFICIENCY=1), so every
   update wrote `tracks[1]` into the adjacent zone element →
   `zalloc_uaf_panic: element modified after free`. Fix: count = highest kind
   bit + 1 (`32 - __builtin_clz(cpu_kind_bits)`). After fix: clean boot, panic
   checks restored, DIAG count 0.

2. **Log return / no BlockIO in OpenDuet** — `arch/arm64/boot/src/logstore.c`:
   OpenDuet on haydn publishes no BlockIO handles at all (and no PartitionInfo),
   so `logdump` stayed zero. ConnectController-all did not help. Workaround:
   native UFS write from the loader (controller 0x1d84000, self-built transfer
   list) with safety checks — read GPT first, require exact name + unique GUID +
   LBA range match of the LUN4 `logdump` partition before writing, write bound =
   partition size, SYNCHRONIZE CACHE + readback compare. Note haydn has **two**
   `logdump` partitions (LUN0 and LUN4); `/dev/block/by-name/logdump` is LUN4.

3. **TLMM address overwritten by LPI pinctrl** — `tools/devicetree.py`:
   `qcom,lpi-pinctrl` also matched the pinctrl regex and, appearing later in the
   tree, overwrote the main TLMM address (0xf100000) with the audio LPI one
   (0x033c0000) → SError on first GPIO access. Fix: exclude `qcom,lpi-pinctrl`
   and `qcom,msm-cdc-pinctrl` from overwriting main TLMM.

4. **Touch bitbang fallback** — `drivers/board/fts.c`: added `fts_bitbang=1`
   (GPIO SPI, skip GENI init), `fts_stage=N` staged diagnostics, and
   `analog_enable` GPIO support (haydn touch analog rail is a GPIO132-enabled
   fixed regulator shared with the panel — must not pull low on shutdown).
   Pins: MISO gpio48, MOSI gpio49, CLK gpio50, CS gpio51, reset gpio22, IRQ gpio23.

5. **Torch channel is board data** — `drivers/board/torch.c`, `board.h`,
   `tools/boards.py`: driver hardcoded channel 0 @ 125 mA; haydn Android torch
   is channel 1 @ 130 mA (single-channel open of the symmetric pair faults with
   status 0x49, no ramp-up). Added optional `channel` / `current_ma` board
   fields (defaults keep reference-phone behaviour).

6. **ADSP mdt hash segment padding** — `drivers/board/mdt.h`: haydn `adsp.mdt`
   hash segment ELF offset is page-aligned (0x1000) past the table end; the
   check required offset == table end exactly. Relaxed to offset ≥ table end
   with table-end + hash length == file size. Also: ADSP memory base must cover
   the actual segment span (0x87300000 + 0x3900000), not the DT reserved-region
   base.

Committed diff so far: 11 files in hakios-xnu-kernel (+476/−55) plus the 1-file
recount fix in the xnu tree. haydn `board.dts`/`soc.dtsi` are gitignored upstream; copies are in [`device/haydn/`](device/haydn/).

## Next

- Speaker (check amp model), mic, sensors over ADSP
- Power-button verification
- GENI SPI / CX power domain (optional; bitbang works)
- Send the committed patches above upstream as PRs / device repo

Happy to split any of these into PRs if wanted.

## Files in this repo

- [`patches/`](patches/README.md) — the two committed patches (xnu recount fix;
  hakios-xnu-kernel haydn bring-up, 11 files)
- [`device/haydn/`](device/haydn/) — `board.dts`, `soc.dtsi`, device README
  (gitignored upstream, copied here)
- [`logs/`](logs/README.md) — boot logs proving each verified step above

## References

- Kernel / drivers: <https://github.com/oosexgang/hakios-xnu-kernel>
- Boot chain / OpenCore packaging: <https://github.com/oosexgang/xnu-opencore>
- Porting guide: <https://hackios-web.vercel.app/zh/guide/your-device>
