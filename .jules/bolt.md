## 2026-06-04 - [Antivirus Exclusion Guidance for Asset-Only Repositories]
**Learning:** In asset-only repositories lacking source code, the primary performance bottleneck is antivirus scanning of standalone PyInstaller executables (causing 5-10s delays). Documentation-based folder exclusion guidance is the most effective performance mitigation to reduce 'time-to-first-success'.
**Action:** Always include a GitHub-native TIP alert with antivirus exclusion instructions in the README of such repositories. Ensure no temporary exploration artifacts are left behind to avoid PR rejection.
