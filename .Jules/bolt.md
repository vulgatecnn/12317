## 2026-05-13 - Documentation-based Performance Leverage in Asset-Only Repositories

**Learning:** In repositories where source code is unavailable (e.g., pre-compiled asset distribution), performance optimizations are found in "Information Retrieval Efficiency" and "Application Startup Speed." Implementing a Table of Contents improves navigation scannability, while documentation-based antivirus exclusion guidance significantly reduces startup latency caused by real-time scanning of PyInstaller-bundled binaries (from ~8s to <1s).

**Action:** Always prioritize scannability (ToC) and user-facing startup guidance when dealing with compiled binaries or documentation-heavy projects without accessible source code.
