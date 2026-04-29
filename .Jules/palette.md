## 2026-04-20 - Documentation as UI for Asset-Only Repositories

**Learning:** In repositories that distribute pre-compiled binaries without source code, the `README.md` serves as the primary "user interface." Applying standard UX principles like a Table of Contents (for scannability) and GitHub-native alert blocks (for visual hierarchy) significantly reduces user friction. Specifically, providing a technical explanation for antivirus false positives (PyInstaller behavior) using a `[!WARNING]` block builds user trust.

**Action:** When working with documentation-centric repositories, treat Markdown headers as navigation elements and use GFM callouts to highlight high-stakes information (downloads, security warnings).
