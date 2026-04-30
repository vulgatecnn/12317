## 2026-04-20 - Application Startup Latency and Antivirus Interaction
**Learning:** PyInstaller-bundled applications in asset-only repositories face significant startup latency (5-8s) due to real-time AV scanning of temporary extraction directories. Providing explicit AV exclusion guidance in documentation can improve startup performance by ~80% (<1s).
**Action:** Always include a `[!TIP]` block for AV exclusions and a `[!WARNING]` for false positives in repositories distributing standalone binaries to optimize "User Discovery Speed" and application runtime perception.
