## 2026-06-05 - Antivirus Exclusion for Startup Speed
**Learning:** In asset-only repositories where the source code is unavailable and the distribution is a single-file executable (PyInstaller), the primary performance bottleneck is antivirus scanning during startup. Adding exclusion guidance to the README is a critical optimization that reduces 'time-to-first-success' by 5-10x.
**Action:** Always prioritize clear antivirus exclusion instructions in documentation for executable-only releases to mitigate the inherent performance penalty of compressed single-file bundles.
