# Boot logs / 启动日志

RAM-boot logs from 2026-12-19 (no partition flashed; log returned via the
`logdump` partition). Generated identity serial/ECID redacted.
2026-12-19 的 RAM boot 日志（未刷任何分区；经 `logdump` 分区回写）。
生成的 identity 序列号/ECID 已脱敏。

| Log | Proves / 验证了什么 |
| --- | --- |
| [2026-12-19-clean12-recount-fix.log](2026-12-19-clean12-recount-fix.log) | Clean boot to launchd/shell after the recount fix, panic checks restored, DIAG 0 / recount 修复后干净启动 |
| [2026-12-19-touch35-input.log](2026-12-19-touch35-input.log) | FT3658U touch: 30 down/move/up input records delivered / 触摸记录送达 |
| [2026-12-19-buttons37-volume.log](2026-12-19-buttons37-volume.log) | Volume up/down: 18 presses each, 0 SPMI failures / 音量键各 18 次 |
| [2026-12-19-torch41-channel1.log](2026-12-19-torch41-channel1.log) | Torch channel 1 @ 130 mA lit full 5 s, no fault / 闪光灯亮满 5 秒 |
| [2026-12-19-smp44-8cores-cpufreq.log](2026-12-19-smp44-8cores-cpufreq.log) | 8 cores up; cpufreq 1804/2419/2841 MHz; thermal armed / 8 核全起、三组频率拉顶 |
| [2026-12-19-ddr46-backlight.log](2026-12-19-ddr46-backlight.log) | DDR bandwidth vote + backlight DCS brightness / DDR 投票、背光 |
| [2026-12-19-adsp51-battery.log](2026-12-19-adsp51-battery.log) | ADSP up, battmgr 49 % / 3.90 V / 32 °C matching Android / ADSP 电池读数 |
| [2026-12-19-display54-panel-scan.log](2026-12-19-display54-panel-scan.log) | display-scan: panel refresh every 16482 µs, readout 8600 µs / 显示扫描通 |
| [2026-12-19-gpu57-adreno-steps1-8.log](2026-12-19-gpu57-adreno-steps1-8.log) | GPU probe steps 1–4, 6–8: CX on, GMU alive 19.2 MHz, SMMU IDs / GPU 探针到 step 8 |
| [2026-12-19-gpu58-adreno-step9.log](2026-12-19-gpu58-adreno-step9.log) | GPU probe step 9: SMMU context 0 readable, fsr=0 / GPU SMMU context 0 可读 |
