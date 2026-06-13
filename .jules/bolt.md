## 2026-06-13 - Documentation-based Performance in Asset-only Repositories

**Learning:** In repositories containing only binary assets and documentation (no source code), technical performance optimizations are limited to documentation-based mitigations for environmental bottlenecks (e.g., antivirus scanning delays) and Information Retrieval Efficiency (IRE). For PyInstaller-based tools, antivirus exclusion guidance can reduce startup latency from ~8s to <1s.

**Action:** Frame antivirus exclusion as a technical optimization for startup latency and implement Table of Contents and GFM alerts ([!TIP], [!IMPORTANT], [!CAUTION]) to maximize IRE and reduce discovery latency.
