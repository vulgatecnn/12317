## 2026-04-19 - PyInstaller Startup Latency via Antivirus Scanning
**Learning:** Single-file executables bundled with PyInstaller often trigger deep real-time scans by antivirus software, causing significant startup delays (5-8s). This is often perceived by users as "sluggishness" or the app not working.
**Action:** Document the use of antivirus exclusions in user-facing documentation to reduce startup time to <1s.
