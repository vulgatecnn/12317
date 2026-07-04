## 2026-07-04 - PyInstaller Startup Latency Mitigation
**Learning:** In asset-only repositories where the application is distributed as a standalone PyInstaller binary, the primary performance bottleneck is antivirus scanning during startup, which can cause delays of 5-10 seconds.
**Action:** Provide technical guidance in the documentation (e.g., README.md) using GFM alert blocks to advise users to exclude the program directory from antivirus scanning, which can reduce startup latency to <1s.
