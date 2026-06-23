## 2026-06-23 - [Antivirus Scanning Bottleneck]
**Learning:** In this asset-only repository containing a PyInstaller-packaged executable, the primary performance bottleneck is the 5-10s delay caused by antivirus software scanning the standalone binary on startup.
**Action:** Implement documentation-based performance optimizations, specifically recommending antivirus folder exclusion to reduce startup latency to <1s.
