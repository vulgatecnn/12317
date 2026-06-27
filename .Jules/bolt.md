## 2026-06-26 - PyInstaller Startup Latency Mitigation
**Learning:** In asset-only repositories where the application is distributed as a standalone PyInstaller binary, antivirus scanning during execution is the primary performance bottleneck, often causing a 5-10 second delay.
**Action:** Implement documentation-based performance optimizations, such as GFM [!TIP] alerts recommending folder exclusion from antivirus scans, to reduce startup latency to <1s and improve "time-to-first-success".
