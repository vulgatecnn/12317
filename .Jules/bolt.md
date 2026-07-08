## 2026-07-07 - [Optimization] Application Startup Speed via AV Exclusion
**Learning:** In asset-only repositories containing PyInstaller binaries (~21.7 MB), the primary performance bottleneck is antivirus scanning, which can delay startup by 5-10 seconds.
**Action:** Provide technical guidance in the README to exclude the application folder from antivirus scans, reducing startup latency to <1s.
