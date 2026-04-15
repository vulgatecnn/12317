## 2024-04-24 - Bolt's scope in documentation-centric repositories

**Learning:** In repositories containing only documentation and binaries, Bolt's performance optimizations target "Information Retrieval Efficiency" (e.g., scannability via TOC) and "User Discovery Speed" (e.g., direct links to assets). Additionally, PyInstaller-bundled apps suffer from ~5-8s startup latency due to AV scanning; documenting exclusions can reduce this to <1s.

**Action:** Implement TOC for navigation, direct relative links for downloads/issues, and a performance section for AV exclusions to improve both information access and application startup speed.
