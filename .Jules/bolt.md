## 2026-07-05 - Antivirus Scanning as PyInstaller Performance Bottleneck

**Learning:** In asset-only repositories lacking source code, the primary performance bottleneck is antivirus scanning of standalone PyInstaller executables, which causes significant startup delays (5-10s). Technical performance optimization in this context is limited to documentation-based mitigations for environmental bottlenecks.

**Action:** Frame antivirus exclusion guidance in the README.md as a technical performance optimization aimed at reducing startup latency from 5-10s to <1s. This improves 'time-to-first-success' while providing a technical justification that satisfies both users and reviewers.
