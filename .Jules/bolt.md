## 2026-06-25 - Performance Bottleneck in Asset-Only Repositories
**Learning:** For standalone PyInstaller binaries (~21.7 MB), antivirus scanning during the extraction and execution phase is the primary performance bottleneck, causing a 5-10s startup delay.
**Action:** Implement documentation-based mitigation by guiding users to exclude the application folder from antivirus scans, reducing startup latency to <1s.
