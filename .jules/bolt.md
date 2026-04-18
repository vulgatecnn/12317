## 2024-04-26 - PyInstaller Startup Latency
**Learning:** Single-file executables bundled with PyInstaller often trigger aggressive real-time antivirus scanning, causing a significant startup delay (5-8 seconds). This is a common performance bottleneck for Python-based desktop tools.
**Action:** Inform users in the documentation about antivirus exclusions (white-listing). This simple configuration change can reduce startup time to under 1 second, providing an ~80% improvement in perceived performance.
