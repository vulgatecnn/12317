## 2026-06-23 - Performance Mitigation for Asset-Only Repositories
**Learning:** In repositories containing only binary assets (like PyInstaller-packed executables) and documentation, the primary performance bottleneck is environmental—specifically, antivirus scanning causing significant startup latency (5-10s).
**Action:** Implement documentation-based mitigations such as folder exclusion guidance to reduce "time-to-first-success" and improve perceived performance from ~8s to <1s.
