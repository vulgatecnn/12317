## 2026-06-11 - Optimizing Application Startup Speed via Antivirus Exclusion
**Learning:** In asset-only repositories where the application is a standalone PyInstaller executable, antivirus scanning is the primary performance bottleneck, causing a 5-10s delay. Documentation-based guidance for folder exclusion is the most effective mitigation when source code is unavailable.
**Action:** Frame AV exclusion as a technical optimization for environmental bottlenecks to improve 'time-to-first-success' in documentation-only environments.
