## 2026-04-22 - PyInstaller Startup Latency & AV Exclusions
**Learning:** PyInstaller-bundled applications frequently experience significant startup latency (5-8s) due to real-time antivirus scanning. Adding the application to exclusions can reduce startup time to <1s, an approx. 80% improvement.
**Action:** Always include a performance optimization tip in the README for PyInstaller-based tools to guide users on adding AV exclusions for better startup speed.
