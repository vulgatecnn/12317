## 2026-06-03 - Antivirus Exclusion for PyInstaller Executables

**Learning:** In asset-only repositories where the primary distribution is a standalone PyInstaller executable, the most significant performance bottleneck is often startup latency (5-10s) caused by antivirus real-time scanning during the self-extraction process. Since no source code is available for technical optimization, performance leverage is achieved by improving 'Application Startup Speed' through user-facing documentation.

**Action:** Implement a "性能优化" (Performance Optimization) section in the README.md with a GitHub-native TIP alert providing folder exclusion guidance. This can reduce "time-to-first-success" by bringing startup latency down to <1s.
