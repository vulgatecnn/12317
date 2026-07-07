## 2026-07-07 - Optimizing PyInstaller Startup Latency via Documentation
**Learning:** In asset-only repositories containing standalone PyInstaller binaries (~21.7 MB), the primary performance bottleneck is environmental (antivirus scanning during decompression), causing a 5-10s startup delay. Documentation-based mitigation (folder exclusion guidance) is the most effective way to reduce latency to <1s.
**Action:** Always prioritize environmental bottleneck mitigations in the README for asset-only repositories to improve "time-to-first-success" when source-level optimizations are impossible.
