## 2026-07-01 - [Antivirus Latency Mitigation]
**Learning:** In asset-only repositories containing PyInstaller binaries, the primary performance bottleneck is startup latency (5-10s) caused by antivirus scanning of the temporary files extracted by the bootloader.
**Action:** Provide technical guidance in the README for folder exclusion to bypass environmental scanning, reducing "time-to-first-success" to <1s.
