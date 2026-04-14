## 2026-04-14 - Documentation Efficiency and Startup Performance
**Learning:** In documentation-only repositories, the README is the primary UI. Information retrieval efficiency can be optimized by adding a Table of Contents and direct download links. Additionally, PyInstaller-bundled apps suffer from significant startup latency (up to 8s) due to real-time AV scanning, which can be optimized via exclusion lists to <1s.
**Action:** Always include a Table of Contents for scannability and document AV exclusion steps for PyInstaller-based executables.
