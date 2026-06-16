## 2026-06-16 - Application Startup Speed via Antivirus Exclusion

**Learning:** In asset-only repositories where the primary distribution is a PyInstaller-based executable, the most significant performance bottleneck is often the "time-to-first-success" delayed by antivirus scanning. For a ~21.7 MB binary, this can cause a startup latency of 5-10 seconds. Documentation-based mitigation (specifically, guidance on folder exclusion) can reduce this environmental bottleneck to <1s.

**Action:** Provide clear technical guidance in the README.md regarding antivirus exclusion to optimize the user's perceived performance and reduce application startup latency.
