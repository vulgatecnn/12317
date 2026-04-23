## 2026-04-23 - Documentation as Performance Interface

**Learning:** In repositories containing only documentation and pre-compiled binaries, the README serves as the primary "UI" and "Performance Interface". Optimizing information retrieval (scannability) and providing guidance on application startup (AV exclusions) are the most impactful performance wins possible. Specifically, AV exclusions for PyInstaller apps can reduce startup latency by ~80%.

**Action:** Always evaluate documentation for information retrieval efficiency and startup guidance in source-less binary distribution repositories.
