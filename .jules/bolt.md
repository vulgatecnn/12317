## 2024-04-18 - Antivirus Exclusion for PyInstaller Apps

**Learning:** PyInstaller-bundled single-file executables experience significant startup latency (often 5-8 seconds) because antivirus software performs real-time scanning each time the compressed contents are extracted to a temporary directory.

**Action:** Explicitly instruct users to add the application to their antivirus exclusion/trust list. This can reduce startup time to less than 1 second, providing an ~80% performance improvement.
