## 2026-07-02 - PyInstaller Startup Latency & AV Exclusion
**Learning:** For standalone PyInstaller binaries (~21.7 MB), real-time antivirus scanning during the extraction process to the temporary directory causes a significant startup delay (typically 5-10 seconds).
**Action:** Provide technical guidance in the README to exclude the program folder from antivirus scans, which can reduce startup latency from ~8s to <1s, significantly improving the 'time-to-first-success' UX.
