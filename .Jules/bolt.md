## 2026-06-30 - PyInstaller Startup Latency in Asset-Only Repos
**Learning:** In repositories containing only binary assets (like this 12371.cn downloader), the primary performance bottleneck is environmental: antivirus software scanning the PyInstaller-packed executable on every launch, causing a 5-10s delay.
**Action:** Implement documentation-based performance mitigations (e.g., [!TIP] alert blocks for AV exclusion) to reduce 'Time-to-First-Success' and improve technical performance for the end user.
