## 2026-06-03 - Optimizing Startup Speed in Asset-Only Repositories

**Learning:** In repositories that distribute standalone PyInstaller executables without source code, the primary performance bottleneck is antivirus scanning, which can delay startup by 5-10 seconds. Providing folder exclusion guidance in the README is the most effective way to reduce 'time-to-first-success'.

**Action:** Add a high-visibility `[!TIP]` alert with antivirus exclusion instructions to the README.md to reduce application startup latency from ~8s to <1s.
