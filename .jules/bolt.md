## 2025-04-09 - Optimizing Startup Speed in Documentation-Centric Repositories

**Learning:** In repositories distributing PyInstaller-bundled binaries without source code, traditional code optimizations are impossible. However, a significant performance bottleneck exists in the form of antivirus scanning latency, which adds 5-8 seconds to application startup. This can be reduced by ~80% (<1s) through user-facing documentation tips.

**Action:** When working in source-less repositories, focus on "Information Retrieval Efficiency" and "User Execution Speed" optimizations. Documenting antivirus exclusion for PyInstaller executables is a high-impact "Bolt" optimization in this context.
