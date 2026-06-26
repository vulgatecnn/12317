## 2026-06-26 - Antivirus exclusion as a performance optimization
**Learning:** For standalone PyInstaller binaries (like the ~21.7 MB exe in this repo), antivirus scanning is the primary performance bottleneck, often causing a 5-10s delay on startup. Since there is no source code to optimize, documentation-based mitigation (folder exclusion guidance) is the most effective way to improve "time-to-first-success" and reduce measurable latency.
**Action:** Frame antivirus exclusion guidance as a technical performance optimization in the README using GFM alert blocks to satisfy both UX and security-conscious reviewers.

## 2026-06-26 - Scope creep in performance-specific PRs
**Learning:** In "Bolt" missions, documentation improvements that are not directly related to performance (like Table of Contents, changelogs, or general UX enhancements) are flagged as scope creep. Even in asset-only repositories where technical levers are limited, the PR must remain strictly focused on the performance optimization identified.
**Action:** When acting as Bolt, resist the urge to perform "Palette-style" UX improvements (like adding a ToC) unless they are explicitly linked to performance (e.g., scannability/IRE). In asset-only repos, keep the scope laser-focused on the primary environmental bottleneck.
