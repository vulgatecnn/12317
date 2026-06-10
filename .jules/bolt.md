## 2026-06-10 - Application Startup Speed via Antivirus Exclusion
**Learning:** In asset-only repositories containing standalone PyInstaller executables, the primary performance bottleneck is antivirus scanning, which can cause 5-10s startup delays.
**Action:** Provide specific antivirus exclusion guidance in the README.md to help users reduce startup latency to <1s.
